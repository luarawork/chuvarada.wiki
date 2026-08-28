# Architecture

Como as peças do Chuvarada se encaixam. Pra tecnologias específicas ver [Stack](Stack), pra schema ver [Database](Database), pra endpoints ver [APIs](APIs).

## Visão geral

```mermaid
flowchart TB
    subgraph Client["Cliente (navegador/PWA)"]
        Map["Mapa Leaflet<br/>(heatmap/município/bairro)"]
        Panel["Painel de detalhe<br/>+ favoritos + relatos"]
    end

    subgraph App["Next.js (App Router)"]
        API["Rotas app/api/*"]
        Pool["Pool pg direto<br/>(bypassa RLS)"]
    end

    subgraph DB["Supabase (Postgres)"]
        Tables["cities, neighborhoods,<br/>risk_scores, weather_cache,<br/>merge_cache, user_reports..."]
        Realtime["Realtime<br/>(postgres_changes)"]
        Locks["system_locks"]
    end

    subgraph Cron["GitHub Actions (7)"]
        MergeJob["update_merge<br/>(hourly)"]
        ScoresJob["update_scores<br/>(hourly, needs: update_merge)"]
        WeatherJob["update_weather<br/>(30min, desacoplado)"]
        ArchiveJob["archive<br/>(2x/dia, 02h+14h UTC)"]
        MonitorJob["monitor-health<br/>(diário)"]
        QualityJob["monitor-quality<br/>(semanal)"]
        NeighborhoodsCacheJob["regenerate-neighborhoods-cache<br/>(diário)"]
        TideJob["update_tide<br/>(diário, 03h UTC)"]
    end

    subgraph External["Fontes externas"]
        MergeSrc["MERGE/CPTEC"]
        OpenMeteo["Open-Meteo"]
        WeatherAPI["WeatherAPI.com"]
        TideSrc["CPTEC maré (inativo)"]
        TideCheckSrc["TideCheck<br/>(UHSLC/FES2022)"]
        B2["Backblaze B2"]
    end

    Map -- "GET /api/neighborhoods, /api/municipalities" --> API
    Panel -- "GET /api/score, /api/forecast, /api/forecast/[id], /api/history" --> API
    Panel -- "POST /api/reports, /api/suggestions" --> API
    API -- leitura pública --> Tables
    API --> Pool --> Tables
    Tables -- muda --> Realtime -- push --> Map

    Panel -- "POST /api/push/subscribe" --> API
    API -- grava --> Tables
    ScoresJob -. bairro muda de nível: POST /api/push/send .-> API
    API -- "Web Push (VAPID)" --> Browser["Service worker do usuário<br/>(mesmo com app fechado)"]

    MergeJob --> MergeSrc
    MergeJob -- grava --> Tables
    MergeJob -. chuva intensa: POST /api/cron/scores/emergency .-> API
    ScoresJob -- lê cache, calcula score --> Tables
    WeatherJob --> OpenMeteo
    WeatherJob -.fallback.-> WeatherAPI
    WeatherJob -- grava --> Tables
    ArchiveJob -- risk_scores, merge_cache,<br/>weather_cache, cron_run_stats --> B2
    API -- lê histórico antigo --> B2
    MonitorJob -- get_db_size(), pg_stat_user_tables --> Tables
    QualityJob -- amostra por região --> Tables
    NeighborhoodsCacheJob -- gera cache ~2MB --> B2
    ScoresJob -- lê cache de bairros<br/>(fallback: Tables) --> B2
    TideJob --> TideCheckSrc
    TideJob -- grava tidecheck_cache,<br/>tide_station_id --> Tables
    ScoresJob -- lê tidecheck_cache<br/>(cache-only, nunca chama a API) --> Tables

    MergeJob -. lock merge_cache_write .- Locks
    ScoresJob -. lock cron_running .- Locks
    TideJob -. lock tide_cron_running .- Locks
```

## Camadas de acesso ao banco

Duas formas distintas de falar com o Supabase, escolhidas por caso de uso:

- **`supabase-js` (client REST, respeita RLS)** — leituras públicas simples do navegador: mapa, busca de cidade, listagem de relatos ativos.
- **Pool `pg` direto (`lib/db.ts`, bypassa RLS)** — tudo que precisa de escrita em lote ou lógica que não deveria ficar exposta via REST: os cronos, upload de bairros/municípios, e as rotas de relato/sugestão (que fazem sua própria validação de dono/rate-limit em vez de depender só de RLS). Usa a connection string direta do Postgres, não o client REST.
- **`supabase-js` com `SUPABASE_SERVICE_KEY` (client admin, bypassa RLS via REST)** — usado só pelos endpoints internos de `/sugestoes` (`/api/suggestions/all`, `/api/suggestions/[id]`), que precisam ler/atualizar sugestões de qualquer usuário — a RLS de `user_suggestions` restringe cada um às próprias (ver [Security](Security)).

## Interface (shadcn/ui)

Componentes de UI migrados pra shadcn/ui (agosto/2026) — Button, Badge, Card, Input, Select, Tabs, ToggleGroup, Switch, Label, Popover, Separator, ScrollArea, Toast, Tooltip, sobre Radix UI (`@radix-ui/react-*`, primitivas sem estilo, acessíveis por padrão) como base. Componentes hand-authored copiando a fonte clássica do shadcn/ui (`components/ui/*.tsx`) em vez de gerados pelo CLI `shadcn@latest` — a versão atual do CLI resolve pra uma geração mais nova incompatível com os tokens de tema já em uso no projeto (CSS variables em `:root`, ver `app/globals.css`). Tema escuro/claro via `components.json` + CSS variables, não classe `dark:` do Tailwind.

## Fluxo do cron (7 GitHub Actions)

O cron de risco foi dividido em 2 partes independentes depois que rodar busca de clima + cálculo de score no mesmo ciclo causou rate-limit em cascata no Open-Meteo sempre que o cache expirava nacionalmente de uma vez:

1. **`merge-and-scores-update.yml`** (a cada hora) — 2 jobs sequenciais via `needs`:
   - `update_merge`: roda `scripts/python/fetch_merge_cptec.py`, grava chuva acumulada/pico em `merge_cache`.
   - `update_scores`: só começa depois que `update_merge` termina — chama `GET /api/cron/scores`, que lê os bairros do cache no B2 (ver abaixo) e recalcula `risk_scores` pra todos eles a partir do `weather_cache`/`merge_cache` já existentes, **sem chamar nenhuma API de clima**. A ordem via `needs` (não offset de horário) evita a race condition de ler `merge_cache` parcialmente atualizado no meio da escrita. `maxDuration=300` (reduzido de 570, teto do plano Hobby da Vercel).
2. **`weather-update.yml`** (a cada 30min) — chama `GET /api/cron/weather`, que atualiza `weather_cache` aos poucos, em lotes pequenos, desacoplado do cron de scores de propósito.
3. **`archive-history.yml`** (2x/dia, 02h e 14h UTC — era 1x/dia) — move `risk_scores`, `merge_cache` (só células "near", ver abaixo), `weather_cache` e `cron_run_stats` pro Backblaze B2 (`scripts/archive_to_b2.ts`), cada um com sua própria janela de retenção, comprimido e particionado por data (ver [Database](Database)). Roda em loop até drenar todo o backlog elegível (sem teto fixo por execução) e loga um aviso se sobrar mais de 10.000 linhas acima da retenção ao final — corrigido depois de um backlog real de vários dias passar despercebido com o teto antigo. Também apaga do B2 arquivos com mais de 1 ano. Passou a rodar 2x/dia (era 1x) pra reduzir o pico de backlog entre execuções depois que a retenção de `risk_scores` caiu de 48h pra 24h (ver [Database](Database)).

   **`archived_at` em `risk_scores` (migração 045, 19/08/2026)** — antes, o archive relia o arquivo do B2 inteiro a cada execução só pra descobrir se uma linha já tinha sido arquivada; com o backlog não drenando (284.830 linhas presas), isso virava releitura repetida do mesmo lote gigante, contribuindo de forma relevante pro egress de 20GB/mês identificado nessa época. Agora a seleção do Postgres já é `WHERE archived_at IS NULL` — uma linha nunca é reselecionada depois de arquivada. O upload pro B2 continua lendo o arquivo existente antes de gravar (ainda necessário: um lote de 50.000 raramente cobre o dia inteiro), só que agora sem precisar checar duplicata por id. Marca `archived_at` primeiro, deleta depois (`deleteArchivedRiskScores`, passo separado) — resiliente a falha no meio.

   **`merge_cache` "far" (células longe de qualquer bairro) não é mais arquivado** — só é deletado direto pelo corte de retenção, sem passar pelo B2. Achado: o volume de far (~265 mil linhas/dia) nunca teve backup real apesar do código tentar (94.261 linhas de um dia sem nenhum byte no arquivo correspondente, enquanto near do mesmo período estava coberto) — causa raiz não determinada. Decisão aceita porque far nunca entra no cálculo de score (só near é lido por `lib/merge.ts`).
4. **`monitor-health.yml`** (diário, substitui o antigo `monitor-database.yml`) — roda `scripts/python/monitor_health.py`, que expandiu de "só tamanho do banco" pra saúde operacional completa: `get_db_size()` (falha se passar de 480MB), backlog do archive, duplicatas em `risk_scores`, scores desatualizados, MERGE estagnado, `weather_cache`/TideCheck obsoletos, relatos expirados sem limpeza, e bloat de tabela via `pg_stat_user_tables` (`n_dead_tup` > 50% — achado depois do bloat de TOAST de `municipalities`, ver [Database](Database)). Abre issue no GitHub quando encontra problema crítico, além de falhar o job.
5. **`monitor-quality.yml`** (semanal, domingo 09h UTC) — roda `scripts/python/monitor_quality.py`, rotacionando por região (Norte/Nordeste/Centro-Oeste/Sudeste/Sul conforme a semana do ano): checa `hydro_proximity` zerado, `terrain_slope` placeholder, centroides fora do Brasil, score/level inconsistente e saturação de `hydro_proximity`. Salva relatório em `docs/reports/qualidade/` (commitado automaticamente) e abre issue no GitHub se achar problema crítico.
6. **`regenerate-neighborhoods-cache.yml`** (diário) — roda `scripts/generate_neighborhoods_cache.ts`, que gera um JSON comprimido (~2MB) com os 28.483 bairros no B2 (`getNeighborhoodsCacheKey()`). Existe porque `update_scores` lendo a tabela `neighborhoods` inteira do Postgres a cada hora sozinho já respondia por uma fração relevante do egress mensal do plano gratuito — ler o cache do B2 elimina essa leitura horária, mantendo só 1 leitura da tabela real por dia.
7. **`tide-update.yml`** (diário, 03h UTC) — chama `GET /api/cron/tide`, que mantém `tidecheck_cache` atualizado dentro da cota gratuita de 50 requisições/dia do TideCheck (ver seção [Maré](#maré) abaixo). Só este cron chama a API do TideCheck de verdade — o Cron A (`update_scores`) só lê o cache já salvo.

`app/api/cron/scores/route.ts` tenta ler o cache de bairros do B2 primeiro; se a leitura falhar ou vier vazia, cai pro fallback direto no Postgres — um bairro/cidade recém-cadastrado só aparece no cache depois da próxima regeneração diária (ou de um `workflow_dispatch` manual), não imediatamente.

Ver [Stack](Stack) e `docs/SETUP_ACTIONS.md` pra configuração; `GET /api/cron/update` (cron único original, um só ciclo fazendo tudo) existe ainda no código como fallback manual depreciado, não faz parte do fluxo de produção.

### Jitter do agendamento do GitHub Actions

O agendamento por `cron:` do GitHub Actions não é exato — confirmado ao vivo comparando os `created_at` reais de execuções consecutivas do `merge-and-scores-update.yml`: em vez de rodar certinho de hora em hora, o intervalo real entre execuções varia, às vezes passando de 1h30–2h. Isso é uma característica conhecida da plataforma (não um bug do projeto) — o GitHub prioriza/atrasa disparos de `schedule` sob carga, mais perceptível em repositórios com menor atividade. Na prática, isso significa que o CityHeader (que mostra o `calculated_at` real do score mais recente, não um relógio fixo de "1x/hora") pode legitimamente mostrar "atualizado há 1-2h" mesmo com tudo funcionando corretamente.

### Notificações push quando um bairro muda de nível

Dentro do próprio `scoreCity()` (`lib/riskScoring.ts`), logo depois de gravar o score e sincronizar `risk_events`/`city_risk_summary`:

1. `getPreviousLevels()` busca o nível anterior de cada bairro em `latest_risk_scores` **antes** de inserir o score novo.
2. `notifyLevelChanges()` compara nível antigo x novo e, pros bairros que passaram a ser `attention`/`critical`, dispara `POST /api/push/send` — fire-and-forget (não usa `await`), pra não atrasar o cron esperando o envio de notificação.
3. `/api/push/send` (protegido por `CRON_SECRET`) busca em `push_subscriptions` quem tem esse bairro favoritado com `notify_on_attention`/`notify_on_critical` ativo, e envia via Web Push API (`lib/webpush.ts`, VAPID). Subscriptions que respondem HTTP 410 (expiradas/revogadas pelo browser) são removidas do banco na hora.
4. O service worker customizado (`worker/index.js`, injetado no `sw.js` gerado pelo `next-pwa`) recebe o evento `push` e mostra a notificação mesmo com o app fechado — clicar nela abre o bairro em questão.

Sem `CRON_SECRET` configurada, `notifyLevelChanges()` simplesmente não tenta (mesmo comportamento fail-closed de `verifyCronSecret`) — o cron de scores nunca falha por causa de notificação.

### Recálculo imediato em chuva intensa

`fetch_merge_cptec.py` (job `update_merge`) verifica, célula por célula, se `rain_72h > 100mm` ou `rain_peak_3h > 30mm` antes de terminar. Se achar alguma, chama `POST /api/cron/scores/emergency` com as células afetadas — o endpoint acha os bairros perto dessas células (mesma fórmula de snap pra grade nativa do MERGE usada em `merge_cache_cells`) e recalcula só eles, na hora, sem esperar `update_scores` rodar no próximo ciclo horário. Reaproveita a mesma função `scoreCity` do Cron A (`lib/riskScoring.ts`), só escopada a um subconjunto de bairros em vez da base nacional inteira.

### Retenção em dois níveis + UPSERT condicional no `merge_cache`

O bbox nacional gera ~167 mil células por execução, mas só uma fração fica perto de algum bairro real (marcadas em `merge_cache_cells`, ver [Database](Database)) — só essas de fato entram no cálculo de `rain_72h`/`rain_peak_3h` de um bairro. `archive_to_b2.ts` usa essa marcação pra reter células próximas por 4 dias e células distantes por só 1, em vez de uma janela única pra tudo.

Separado disso, o `UPSERT` do `fetch_merge_cptec.py` só reescreve uma linha quando algum valor muda de verdade (`WHERE merge_cache.rain_72h IS DISTINCT FROM excluded.rain_72h OR ...`) — como o cron roda de hora em hora mas o produto MERGE DAILY só publica 1x/dia, a maioria das ~167 mil células teria o mesmo valor de uma hora pra outra; sem essa condição, o Postgres gerava uma tupla morta por célula a cada execução, e o autovacuum nem sempre dava conta do ritmo num plano de recursos limitados — foi a principal causa de o banco encher mais rápido do que o esperado mesmo com a retenção correta.

O `UPSERT` também não usa mais `RETURNING id` — a cláusula só servia pra contar quantas linhas foram inseridas/alteradas no log (`len(result)`), e trazer de volta 1 UUID por linha alterada em cada lote de 500 tinha um custo de egress real. `conn.row_count` (API nativa do `pg8000`) lê a mesma contagem direto do command tag que o Postgres já devolve (`"INSERT 0 N"`), sem transferir nenhuma linha de dado de volta — mesmo resultado, sem o tráfego extra.

Egress do Supabase após essas otimizações (cache de bairros no B2 + remoção do `RETURNING id`, somado à remoção anterior da coluna `geometry` bruta): ~150-200MB/dia, redução de ~90% em relação ao pico de ~2GB/dia antes dessas otimizações. Fonte: dashboard Supabase, agosto/2026.

### Salvaguarda contra MERGE estagnado

O UPSERT condicional acima tem um efeito colateral: `fetched_at` avança sempre que **qualquer** coluna monitorada muda, inclusive `is_near_neighborhood` sozinho — então uma célula pode parecer "fresca" pelo teto normal de atualidade (`MERGE_MAX_AGE_HOURS`) mesmo com `rain_72h`/`rain_peak_3h` travados há dias, sem chuva nenhuma mudando de verdade. Pra cobrir esse caso, `merge_cache` tem uma coluna separada, `last_changed_at`, que só avança quando `rain_72h` OU `rain_peak_3h` mudam de verdade. `getBestRainData()` (`lib/weather.ts`) trata uma célula com `last_changed_at` parado há mais de 24h como não confiável e usa a Open-Meteo sozinha, em vez de reforçar um valor travado — ver [Score Model](Score-Model) pro caso real que motivou essa salvaguarda. `app/api/cron/scores/route.ts` conta e loga quantas células ficam nesse estado a cada rodada.

### Proteção contra execução concorrente

`system_locks` (tabela simples de lock por chave + timestamp) evita 2 problemas distintos — uma chave por cron, cada um com seu próprio TTL (ver [Database](Database) pra tabela completa):

- `merge_cache_write` (máx. 30min): protege a escrita do `fetch_merge_cptec.py` — se o cron de scores rodasse no meio dessa escrita, leria célula parcialmente atualizada.
- `scores_cron_running`/`weather_cron_running`/`tide_cron_running` (20-25min conforme o cron): evita 2 disparos simultâneos do mesmo cron (ex: disparo manual de teste enquanto o agendado já está no meio do ciclo).

## Pesos do modelo por região

`calculateScore()` (`lib/score.ts`) recebe o estado do bairro e busca os pesos da região correspondente em `lib/scoreConfig.ts` (5 regiões: nordeste/sul/sudeste/centro-oeste/norte) em vez de usar uma constante fixa — estrutura pronta pra calibração regional futura, embora os valores ainda sejam idênticos entre regiões hoje. Ver [Score Model](Score-Model) pro detalhe completo.

## Reprocessamento de hydro_proximity com ordem de Strahler

`scripts/python/process_bho_strahler.py` (novo, complementar a `process_bho.py`) recalcula `hydro_proximity` ponderando pela ordem de Strahler (`nuordemcda`) e área de bacia contribuinte (`nuareabacc`) da BHO/ANA, em vez de tratar todo curso d'água com o mesmo peso — o cálculo original (`unary_union` de toda a hidrografia) deixava a variável saturada perto de 1,0 pra 99% dos bairros do país. Aplicado nacionalmente (28.483 bairros, 27 estados + DF); o script ganhou depois um `--ids-file` pra reprocessar só um subconjunto (usado no reprocessamento pós-correção de centroide de distritos, ver abaixo). Ver [Score Model](Score-Model) pro detalhe dos pesos e do impacto medido, e [ADR-008](https://github.com/luarawork/chuvarada/blob/main/docs/architecture/ADR-008-strahler-hydro-proximity.md) pra decisão completa.

## Distritos vs bairros

O banco tem dois tipos de unidade intraurbana:
- `name_source='bairro'`: shapefile de bairro real do IBGE
- `name_source='distrito'`: distrito administrativo (fallback,
  usado quando o município não tem shapefile de bairro completo)

Distritos cobrem áreas rurais grandes — em 821 municípios, com
área média >10× maior que os bairros reais do mesmo município
(casos extremos concentrados na Amazônia). Centroides corrigidos
em agosto/2026 (10.542 distritos) para centroide ponderado pela
população do Censo 2022, em vez do centroide geométrico do
polígono inteiro — ver [Database](Database) pro detalhe do
reprocessamento. Diferenciação visual no mapa (borda tracejada,
aviso no DetailPanel) ainda não implementada — ver [Roadmap](Roadmap).

## Camadas de fallback de clima

`getBestRainData()` decide a fonte de `rain_72h`/`rain_peak_3h`: usa o maior valor entre MERGE e Open-Meteo quando ambos disponíveis (um evento convectivo muito localizado pode escapar da grade de ~10km do MERGE), ou só Open-Meteo se o MERGE estiver indisponível/desatualizado (>6h). Pra `rain_1h`/vento/umidade/pressão, a cadeia é: Open-Meteo (camada 1) → WeatherAPI.com (camada 2, só quando a cota da Open-Meteo esgota) → cache existente → valores neutros. Ver [Score Model](Score-Model) e [APIs](APIs) pro detalhe de cada fonte.

## Previsão de risco pros próximos 7 dias

`GET /api/forecast/[neighborhoodId]` (distinto de `GET /api/forecast`, que é a previsão de **clima** ~12h por lat/lng usada na aba "Próximas horas" do painel) — `lib/riskForecast.ts` busca a previsão diária de chuva na Open-Meteo (`past_days=2&forecast_days=7`, os 2 dias passados servem só pra compor o `rain_72h_accumulated` do primeiro dia e são descartados do resultado final) e roda `calculateScore()` uma vez por dia com vento/umidade/pressão neutros (só a chuva prevista varia de fato). Cada dia carrega uma `confidence` que decai linearmente de 1,0 (hoje) a 0,4 (dia 7) — refletido na UI como opacidade decrescente do selo de nível. Ver [Score Model](Score-Model) e [APIs](APIs) pro contrato completo.

## Maré

Fonte primária (CPTEC/INPE, `tide_cache` mensal) segue inativa desde 2018 — todo bairro costeiro caía no `tide_level = 0,5` (neutro) até a integração abaixo.

**TideCheck (tidecheck.com) — implementado e em produção, rollout praticamente completo.** 115 cidades costeiras (`cities.tide_code is not null`); **113 já com estação atribuída e cache válido** (29 UHSLC real + 84 FES2022 modelo, verificado 19/08/2026), faltam só 2. Cada cidade tem uma estação própria atribuída uma única vez (`cities.tide_station_id`/`tide_station_type`/`tide_station_distance_km`, raio de busca de 50km) — prioriza estação real da rede **UHSLC** sobre ponto do modelo global **FES2022** quando as duas existem no raio. `scripts/one-off`-style cron (`app/api/cron/tide/route.ts`) roda 1x/dia às 03h UTC:

1. Atribui estação pras cidades que ainda não têm (custa 1 requisição cada).
2. Reabastece `tidecheck_cache` das cidades cuja série de maré prevista está perto de vencer.

Diferente do plano original (1 requisição/cidade/dia), cada busca traz a série prevista de **~10 dias inteira** (não só o ponto atual) — o nível "agora" é sempre interpolado da série já em cache, sem chamada de rede nenhuma. Isso faz o regime permanente precisar de só ~13-15 cidades/dia (bem dentro da cota de 50/dia), mesmo com 115 cidades cadastradas. `lib/cptec.ts` (`getTideLevelCacheOnly`, usada pelo Cron A) e `getTideLevel` (usada fora de cron) leem `tidecheck_cache` só como cache — nenhuma delas chama a API do TideCheck diretamente. Sem cache válido pra uma cidade ainda, o fallback continua sendo o neutro (0,5). Ver [Database](Database) e [Score Model](Score-Model).

## Carregamento do mapa por viewport

Nem bairros nem municípios carregam a base inteira de uma vez — o cliente busca por bounding box do mapa visível (`/api/neighborhoods`, `/api/municipalities`), com debounce de 300ms nos eventos de mover/dar zoom do Leaflet. Municípios (poucos, ~5.570) são buscados uma única vez com um bbox nacional fixo em vez de refazer a cada movimento — bairros (28.483, pesados demais pra carregar de uma vez) continuam sob demanda por viewport.

## Segurança e rate limiting

Ver [Security](Security) pro modelo de segurança completo (RLS, autenticação de cron, rate limiting por IP em endpoints públicos, headers de segurança).
