# Stack Técnico

## Frontend
- Next.js 14 + TypeScript
- Tailwind CSS
- Leaflet.js + OpenStreetMap (CartoDB Dark Matter)
- **Canvas renderer** (`preferCanvas: true`, 21/07/2026) em vez do SVG padrão do Leaflet — com milhares de bairros num viewport largo, SVG cria um `<path>` por polígono (pesado de estilizar/repintar); Canvas desenha tudo numa única superfície de bitmap.
- Turf.js (análise geoespacial)
- Framer Motion (animações)
- Recharts (gráfico de histórico de score)
- next-pwa (Progressive Web App, service worker desabilitado em desenvolvimento)

## Backend / Dados
- Supabase (PostgreSQL + Auth + Realtime + Storage)
- Cron job a cada hora (`app/api/cron/update`), disparado por GitHub Actions
- Pool `pg` direto para inserts em lote
- `city_risk_summary` — tabela (não view) mantida pelo próprio cron, alimenta o modo cidade no zoom-out (ver abaixo)

## Carregamento por viewport (21/07/2026)

O Supabase/PostgREST tem um teto rígido de 1.000 linhas por requisição (confirmado: nem um `Range` header explícito pedindo mais consegue passar disso). Com 24.556 bairros, o carregamento único antigo só mostrava ~4% do Brasil — e nenhum bairro de São Paulo entrava nesse recorte por acaso, dando a falsa impressão de "sem dado".

- `/api/neighborhoods` filtra por bounding box do viewport atual (`centroid_lat`/`centroid_lng` pré-calculados, com índice dedicado), com o score mais recente já embutido via `LEFT JOIN LATERAL` (não a view `latest_risk_scores` — ver [Database](Database) sobre por quê).
- Debounce de 300ms no `moveend`/`zoomend` do Leaflet.
- Supabase Realtime assina só os bairros carregados no viewport (filtro server-side até 500 ids, client-side como fallback acima disso).
- `mergeNewerScores()` compara `calculated_at` antes de aceitar um score recebido — evita que um fetch de viewport atrasado sobrescreva um score mais novo já recebido via Realtime.

## Modo cidade no zoom-out (21/07/2026)

Abaixo do zoom 10, o mapa mostra 1 `CircleMarker` por cidade (colorido pelo pior nível entre seus bairros) em vez de polígonos — ilegíveis nessa escala e caros de carregar (payload de geometria de um viewport largo chega a ~9MB). `/api/cities-summary` serve isso a partir de `city_risk_summary`, uma tabela real atualizada pelo próprio cron (não uma view calculada por request — medido que isso levaria 1-3s por request, rápido demais de repetir a cada hora mas devagar demais pra manter o mapa interativo).

## Clima

Arquitetura em camadas (`lib/weather.ts`), com histórico de mudanças relevante:

1. **OpenWeatherMap** (18/07) → **Open-Meteo** (19/07): o plano gratuito da OpenWeatherMap não tem endpoint de histórico — `rain_72h` estava sendo calculado a partir de previsão futura, não de chuva observada.
2. **Open-Meteo** → **WeatherAPI.com** como camada 1 (21/07): tentativa de migração por causa de cota, usando um plano Business contratado.
3. **WeatherAPI.com → Open-Meteo de volta** como camada 1, no mesmo dia (21/07/2026): a cota real da Open-Meteo (10.000/dia) é maior que o plano gratuito da WeatherAPI (3.333/dia), e o plano Business contratado só é válido até 28/07/2026 — não é uma solução durável. WeatherAPI.com ficou como **camada 2** (reserva de emergência).

Camadas atuais, em ordem:
1. **Open-Meteo** — `rain_1h`/vento/umidade/pressão, e também `rain_72h`/`rain_peak_3h` via `past_days=3` comparado com o MERGE (usa o maior valor, `getBestRainData()`).
2. **WeatherAPI.com** — só se a Open-Meteo falhar ou esgotar a cota do dia.
3. **`weather_cache` existente (<24h)** — se as duas chamadas de rede falharem.
4. **Neutro** — último recurso, nunca deixa um bairro sem nenhum dado.

- Busca por célula geográfica de ~10km (grade 0,1°, `lib/grid.ts`) — cidades pequenas (até 10 bairros) usam célula única no centro da cidade; só cidades grandes têm sub-grade por bairro.
- TTL do cache secundário (vento/umidade/pressão/`rain_1h`): 24h se a célula está seca, 3h se o MERGE mostra chuva ativa — `rain_72h`/`rain_peak_3h` sempre vêm do MERGE "de graça", em todo ciclo, chuva ou não.
- Rate limiting interno: contador diário de chamadas (não mais por hora, desde a expansão nacional), fallback para cache expirado, modo `WEATHER_CACHE_ONLY` para desenvolvimento sem consumir cota.

## Precipitação acumulada/pico — MERGE/CPTEC

- Fonte principal de `rain_72h`/`rain_peak_3h` em todo o país: satélite (GPM/IMERG) + pluviômetros do INMET, combinados pelo CPTEC/INPE numa grade de ~10km.
- `scripts/fetch_merge_cptec.py`, rodando a cada hora via GitHub Actions, grava em `merge_cache`.
- Roda **antes** do cron de scores no mesmo workflow (`needs: update_merge`) — rodar os dois em paralelo causava uma race condition real (incidente de Natal, 21/07/2026): parte dos bairros lia célula já atualizada nessa rodada, parte lia célula ainda não tocada.

## Maré

- CPTEC/INPE (scraping HTML da tábua oficial da Marinha do Brasil) — **atualmente fora do ar** (ver [APIs](APIs)).
- `lib/cptec.ts` via `cheerio`.
- Cache mensal no Supabase.
- Fallback para nível neutro (0,5) — formalizado como decisão deliberada (não workaround temporário) até uma fonte alternativa real ser viabilizada.
- `EMPTY_TIDE_RETRY_HOURS=24` evita bater no endpoint morto a cada ciclo de cron por cidade costeira.
- 110 municípios costeiros com `tide_code` (de 292 costeiros no total).
- Municípios a >80km de qualquer estação ficam sem `tide_code` (decisão deliberada).

## Pré-processamento
- Python + geopandas + rasterio + shapely (STRtree para índice espacial em escala nacional) + pyogrio
- Scripts em `/scripts/`
- Dados brutos em `dados-brutos/` (fora do git para arquivos grandes)

## Automação
- GitHub Actions: `.github/workflows/merge-and-scores-update.yml`, 1 workflow horário com 2 jobs sequenciais (`update_merge` → `update_scores` via `needs`)
- `system_locks` no banco protege contra 2 disparos simultâneos do cron (manual + agendado) e contra a race condition entre o script do MERGE e o cron de scores

## Deploy
- Plano futuro (Netlify/Vercel cogitados, ainda não decidido)
