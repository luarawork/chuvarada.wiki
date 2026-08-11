# Stack Técnico

## Frontend

- Next.js 14 (App Router) + TypeScript
- Tailwind CSS
- shadcn/ui + Radix UI (`@radix-ui/react-*`) — Button, Badge, Card, Input, Select, Tabs, ToggleGroup, Switch, Label, Popover, Separator, ScrollArea, Toast, Tooltip. Componentes hand-authored (CLI `shadcn@latest` incompatível com os tokens de tema já em uso) — ver [Architecture](Architecture)
- Leaflet.js + tiles CartoDB (Voyager, tema claro, padrão; `dark_all`, tema escuro, como opção)
- Canvas renderer (`preferCanvas: true`) em vez do SVG padrão do Leaflet — com milhares de polígonos num viewport largo, SVG cria um `<path>` por feature (caro de repintar); Canvas desenha tudo numa única superfície de bitmap.
- Turf.js — centroide, simplificação de geometria (Douglas-Peucker)
- Framer Motion — animações do painel de bairro, `AlertCard`, favoritos
- Recharts — gráfico de histórico de score no painel
- next-pwa — Progressive Web App (service worker desabilitado em dev)
- `web-push` — notificações push via VAPID (ver seção própria abaixo e [Features](Features)/[APIs](APIs))

## Modos de visualização por zoom

| Zoom | Modo | O que aparece | Fonte |
|---|---|---|---|
| < 7 | Heatmap | Polígonos municipais bem translúcidos (`fillOpacity` 0,20), sem rótulo | `/api/municipalities` |
| 7 – 10 | Município | Mesmos polígonos, mais opacos (`fillOpacity` 0,40), tooltip com nome/nível no hover | `/api/municipalities` |
| ≥ 10 | Bairro | Polígonos de bairro reais, abre `DetailPanel` ao clicar | `/api/neighborhoods` |

A tabela `municipalities` guarda a geometria simplificada usada nos 2 primeiros modos — ver [Database](Database).

## Carregamento de dados

- Carregamento dinâmico por viewport (bounding box do mapa), não a base inteira de uma vez — o Supabase/PostgREST tem um teto de 1.000 linhas por request, e carregar tudo de uma vez também estourava o payload.
- `/api/neighborhoods`: bairros visíveis + score mais recente via `LEFT JOIN LATERAL ... LIMIT 1` (mais rápido que a view `latest_risk_scores` num filtro de bbox pequeno).
- `/api/municipalities`: municípios visíveis + agregado por cidade (`city_risk_summary`).
- Debounce de 300ms nos eventos `moveend`/`zoomend` do Leaflet.

## Backend / dados

- Supabase (Postgres gerenciado + Auth + Realtime + RLS)
- Acesso server-side via pool `pg` direto (não o client REST do Supabase) — mais controle de performance em operações em lote (upload de bairros, cron).
- 7 GitHub Actions agendadas (ver [Architecture](Architecture) pro fluxo completo e `docs/SETUP_ACTIONS.md` pra configuração):
  - `merge-and-scores-update.yml` (a cada hora) — 2 jobs sequenciais via `needs`: `update_merge` roda o MERGE/CPTEC, `update_scores` só começa depois que ele termina. A ordem por `needs` (não por horário) corrige uma race condition real descoberta em produção: rodar os dois fora de ordem fazia parte dos bairros lerem célula de `merge_cache` já atualizada e parte lerem célula ainda não tocada na mesma rodada.
  - `weather-update.yml` (a cada 30min) — mantém `weather_cache` atualizado aos poucos, desacoplado do cron de scores de propósito (rodar os dois juntos fazia a base inteira precisar de clima fresco de uma vez sempre que o cache expirava nacionalmente, disparando rate-limit em cascata no Open-Meteo).
  - `archive-history.yml` (2x/dia, 02h e 14h UTC) — move `risk_scores`, `merge_cache`, `weather_cache` e `cron_run_stats` pro Backblaze B2, cada um com sua própria janela de retenção (ver [Database](Database)).
  - `monitor-health.yml` (diário) — verifica saúde operacional completa do banco (tamanho via `get_db_size()`, backlog do archive, duplicatas, bloat de tabela, etc.) e falha o job/abre issue se achar algo crítico — ver [Architecture](Architecture).
  - `monitor-quality.yml` (semanal) — checa qualidade dos dados geoespaciais (hydro_proximity zerado, centroides fora do Brasil, etc.), rotacionando por região.
  - `regenerate-neighborhoods-cache.yml` (diário) — gera o cache de bairros no B2 usado pelo Cron A.
  - `tide-update.yml` (diário, 03h UTC) — atualiza `tidecheck_cache` via TideCheck.
- `system_locks` previne execução concorrente: uma chave por cron (`merge_cache_write`, `scores_cron_running`, `weather_cron_running`, `tide_cron_running`), TTL de 20-30min conforme o caso — ver [Database](Database) pra tabela completa.

## Precipitação (fontes em ordem de prioridade)

1. **MERGE/CPTEC** — `rain_72h` e `rain_peak_3h` (satélite GPM/IMERG + pluviômetros do INMET, grade ~10km, ~3,5h de latência).
2. **Open-Meteo** — `rain_1h`, vento, umidade, pressão (camada 1 para essas variáveis).
3. **WeatherAPI.com** — fallback de emergência, só quando a Open-Meteo esgota a cota do dia.
4. **Cache existente** — fallback se as duas APIs falharem no mesmo ciclo.
5. **Valores neutros** — último recurso, sem nenhum cache aproveitável.

## Maré

- CPTEC/INPE — **inativo** (a página retorna a tábua de marés genuinamente vazia pra qualquer estação/mês/ano testado).
- Fallback neutro: `tide_level = 0,5` pra todo bairro costeiro, todo o país.
- Cache (`tide_cache`) tenta renovar a cada 24h, mas o serviço não devolve dado real desde que foi confirmado fora do ar.
- Alternativas investigadas: webservice estruturado da Marinha (descontinuado em 2018); PDF anual por estação da Marinha (tecnicamente parseável via `pdfplumber`, mas as páginas de listagem do ano corrente retornam 403/WAF).

## Notificações push

- `web-push` (server) + Web Push API nativa do browser (client) — sem provedor terceirizado (Firebase, OneSignal etc.), autenticação via VAPID.
- `lib/webpush.ts`: `setVapidDetails()` uma vez no módulo, `sendPushNotification()` por subscription, `formatPushMessage()` monta título/corpo/URL de destino.
- Service worker customizado em `worker/index.js` — o `next-pwa` (`customWorkerDir: "worker"`) detecta esse arquivo automaticamente, compila e injeta (`importScripts`) no `sw.js` gerado, sem precisar de configuração adicional de build.
- `hooks/usePushNotifications.ts` no client: pede permissão do browser, converte a chave pública VAPID de base64url pra `Uint8Array` (`urlBase64ToUint8Array()` — necessário porque `PushManager.subscribe` exige `BufferSource`, não aceita string), e fala com `/api/push/subscribe`.
- Chaves VAPID geradas uma vez, guardadas em `.env.local` (dev) e nas variáveis de ambiente da Vercel (produção): `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_EMAIL`.
- iOS só entrega push a um PWA instalado (Add to Home Screen); Android/Chrome funciona direto no navegador, sem instalar.

## Rate limiting

- Open-Meteo: limite interno de 9.500 chamadas/dia (cota gratuita real: 10.000/dia).
- WeatherAPI.com: limite interno de 3.000 chamadas/dia (cota gratuita: ~3.333/dia; um plano Business com cota bem maior foi contratado por um período — ver [Roadmap](Roadmap) sobre a renovação/decisão de manter ou não, não é solução durável por si só).
- TTL seletivo do `weather_cache`: 3h se o MERGE mostra chuva ativa na célula, 24h se seca.
- `DailyRateLimiter` interno conta chamadas por dia e cai pro cache expirado quando o limite é atingido.

## Pré-processamento geoespacial

- Python + geopandas + rasterio + shapely + pyogrio (STRtree pra índice espacial em vez de `unary_union` + loop — a abordagem antiga não terminava em tempo viável pra Sul/Sudeste).
- Scripts em `scripts/` (download, processamento por estado/cidade, upload em lote).
- Dados brutos em `dados-brutos/` — os maiores (shapefiles de setores censitários que passam de 100MB, o geopackage nacional da BHO, etc.) ficam fora do git, recriáveis rodando os scripts de novo (ver `.gitignore`).

## Deploy

- **Em produção**: [chuvarada.vercel.app](https://chuvarada.vercel.app).
- **Cron: decidido.** GitHub Actions é a única fonte de agendamento (ver acima) — os cron nativos de Vercel e Netlify que existiam no código foram removidos de propósito pra eliminar o risco de disparo duplicado (ver [Architecture](Architecture) e `docs/diagnostico_agendadores_cron.md`).
- Secrets da GitHub Action configurados (`SUPABASE_CONNECTION_STRING`, `CRON_SECRET`, `APP_URL`, os 4 do Backblaze B2, `SUPABASE_URL`/`SUPABASE_ANON_KEY` do monitor de banco) — ver [docs/SETUP_ACTIONS.md](https://github.com/luarawork/chuvarada/blob/main/docs/SETUP_ACTIONS.md).
