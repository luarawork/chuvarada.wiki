# Banco de Dados

Supabase (Postgres gerenciado). Todas as tabelas com escrita em lote (upload de bairros, cron) são acessadas via pool `pg` direto, que bypassa RLS — não há `SUPABASE_SERVICE_ROLE_KEY` configurada.

## Tabelas

### cities — 5.570 municípios (27 estados, Brasil inteiro)
`id`, `name`, `state`, `lat`, `lng`, `tide_code`, `data_level` (full/partial/minimal), `active`, `created_at`

Critério de `data_level` (sem mudança na expansão pra Centro-Oeste/Norte):
- **full** (3): Salvador, Recife, Natal — bairro real + hidrografia municipal própria combinada com a BHO nacional.
- **partial** (167): hidrografia local/regional real e integrada (não só identificada) — Aracaju (MapAju) e os 71 municípios de Sergipe (SERhidro), os municípios costeiros marcados nas expansões anteriores, e 5 municípios costeiros do Norte (Macapá/Calçoene-AP, Afuá/Bragança/Soure-PA) que casaram bairro real + litoral no critério automático.
- **minimal** (5.400): só clima + SRTM + BHO nacional, sem refinamento local. Inclui todo o Centro-Oeste/Norte, onde além disso o modelo tem a limitação estrutural de não capturar cheias sazonais de rio (ver [Cobertura](Cobertura)).

**Nota sobre granularidade natural do Censo**: 384 municípios têm `name_source='bairro'` por granularidade natural do Censo 2022, sem nenhum processamento adicional de hidrografia local ou maré. Foram mantidos em `data_level='minimal'` porque a granularidade de bairro por si só não justifica upgrade — o critério é qualidade dos dados de risco (hidrografia, maré), não nomenclatura. Ver [Cobertura](Cobertura) para os detalhes de cada caso realmente integrado.

### neighborhoods — 28.483 bairros/distritos/subdistritos
`id`, `city_id`, `name`, `name_source` (bairro/subdistrito/distrito), `geometry` (GeoJSON original), `geometry_simplified` (Douglas-Peucker ~100m, migração 021), `terrain_slope`, `hydro_proximity`, `is_coastal`, `centroid_lat`/`centroid_lng` (migração 019, indexado), `created_at`

- `geometry_simplified` é o que os endpoints de viewport servem por padrão — corta boa parte do payload sem distorcer visivelmente o bairro; `geometry` original fica preservada intacta.
- `name_source`: `bairro` = `NM_BAIRRO` real do Censo; `subdistrito`/`distrito` = fallback quando o município não tem bairro nomeado (aparece como "Área sem denominação oficial" na UI).

### risk_scores — série temporal de score por bairro
`id`, `neighborhood_id`, `score`, `level` (normal/attention/critical), `rain_1h`, `rain_72h`, `rain_intensity`, `rain_peak_3h` (migração 012), `rain_source` (migração 015), `terrain_slope`, `hydro_proximity`, `tide_level`, `wind_speed`, `wind_direction`, `humidity`, `pressure`, `auto_critical`, `auto_critical_reason`, `calculated_at`

Índice `risk_scores_neighborhood_time (neighborhood_id, calculated_at desc)` — usado tanto pela view `latest_risk_scores` quanto pelo `LEFT JOIN LATERAL` do endpoint de viewport.

### risk_events — eventos notáveis (início/fim de período num nível)
`id`, `neighborhood_id`, `level`, `peak_score`, `started_at`, `ended_at`, `confirmed`

### tide_cache — cache mensal da tábua de maré por cidade
`id`, `city_id`, `month`, `year`, `data` (jsonb), `cached_at`

### weather_cache — cache de clima por célula geográfica (~5km)
`id`, `city_id`, `lat`, `lng` (coordenada da célula, migração 009 — antes era 1 clima por cidade inteira), `rain_1h`, `rain_72h`, `rain_intensity`, `rain_peak_3h`, `rain_source`, `weather_source` (migração 013/017 — qual camada do fallback), `wind_speed`, `wind_direction`, `humidity`, `pressure`, `fetched_at`

### merge_cache — cache da precipitação MERGE/CPTEC por célula (~10km)
`id`, `lat`, `lng`, `grid_lat`, `grid_lng`, `rain_72h`, `rain_peak_3h`, `data_date`, `data_hour`, `source`, `fetched_at`. Unique em `(grid_lat, grid_lng, data_date)`.

### system_locks — locks de execução (migração 018)
`key`, `locked_at`, `locked_by`. Chaves em uso: `merge_cache_write` (máx. 30min, protege `fetch_merge_cptec.py`) e `cron_running` (máx. 15min, protege `/api/cron/update`) — evita tanto 2 disparos simultâneos do cron quanto a race condition entre os dois scripts (ver incidente de Natal, [Score Model](Score-Model)).

### city_risk_summary — agregado por cidade pros modos heatmap/município (migração 022)
`city_id`, `name`, `state`, `lat`, `lng`, `data_level`, `max_score`, `worst_level`, `critical_count`, `attention_count`, `last_updated`, `refreshed_at`

**Tabela real**, não view — mantida pelo próprio cron logo depois de calcular o score de cada bairro de uma cidade (já com o resultado em memória). Medido com `EXPLAIN ANALYZE` que agregar isso ao vivo por request levava 1 a 3 segundos mesmo com índice — inviável pra manter o mapa interativo.

### municipalities — polígonos municipais pros modos heatmap/município (migração 023)
`id`, `city_id`, `name`, `state`, `geometry_simplified`, `centroid_lat`, `centroid_lng`, `created_at`

`geometry_simplified` com tolerância 0,02° — escolhida depois de medir que a tolerância original (0,005°) levava ~7,4s/7,7MB pra carregar o Brasil inteiro no modo heatmap; 0,02° cobre os 5.567 municípios com polígono casado em ~1,3s/3,2MB.

A coluna `geometry` (resolução plena) foi removida na migração 024 — nunca era lida em lugar nenhum do app (só `geometry_simplified`, ver `app/api/municipalities/route.ts`), e pra malha nacional inteira ela sozinha gerava um GeoJSON de 604MB que estourava o limite de string do Node no upload. Peso morto real, não só contorno de limite.

### user_favorites — bairros salvos por usuário
`id`, `user_id` (`auth.users`), `neighborhood_id`

### notifications — histórico de notificações push
`id`, `user_id`, `neighborhood_id`, `level`, `message`, `sent_at`. Schema existe; UI e lógica de envio ainda não implementadas.

### historical_events — eventos históricos para validação do modelo
`id`, `city_id`, `neighborhood_id` (sempre `null` hoje), `event_type`, `event_date`, `source`, `raw_data`, `created_at`. 55 eventos importados (precipitação extrema INMET, Salvador/Recife/Natal) — granularidade de cidade, não de bairro (o S2ID não tinha eventos de alagamento datados por bairro).

### user_reports — relatos de alagamento feitos por usuários (migração 026)
`id`, `lat`/`lng`, `neighborhood_id`, `city_id`, `severity` (leve/moderado/grave), `description`, `user_id` (nulo se anônimo), `is_anonymous`, `ip_hash`, `confirmations`/`denials`, `status` (active/resolved/expired/removed), `resolved_at`, `model_score`/`model_level`/`model_rain_72h`/`model_rain_peak_3h` (contexto do modelo no momento do relato, pra cruzamento futuro — ver `/analise`), `created_at`, `expires_at`, `app_version`, `user_agent`.

Realtime habilitado (`postgres_changes` em INSERT/UPDATE) — é o que faz o mapa atualizar sem refresh quando alguém cria ou reage a um relato.

### report_reactions — confirmações/negações de relatos por outros usuários (migração 026)
`id`, `report_id`, `user_id` (nulo se anônimo), `ip_hash`, `reaction` (confirm/deny), `created_at`. Unique em `(report_id, user_id)` e `(report_id, ip_hash)` — 1 reação por pessoa por relato.

### user_suggestions — sugestões enviadas pelo modal compartilhado (migração 027, `ip_hash` na 030)
`id`, `user_id` (nulo se anônimo), `type` (bug/feature/data/coverage/other), `description`, `contact_email`, `status` (open/reviewing/closed), `ip_hash`, `created_at`.

### cron_run_stats — estatísticas do ciclo mais recente do cron (migração 017)
`id`, `total_cities`, `openmeteo_count`, `weatherapi_fallback_count`, `cache_emergency_count`, `neutral_fallback_count`, `completed_at`. Alimenta `GET /api/health` — os contadores de rate limit em memória do processo não sobrevivem a um cold start serverless, então esta tabela é a única fonte confiável em produção pra saber a distribuição de fontes de clima do ciclo mais recente.

## Views

### latest_risk_scores (migração 008, recriada na 020)
`select distinct on (neighborhood_id) * from risk_scores order by neighborhood_id, calculated_at desc`

- **Bug corrigido na migração 020**: uma view `select *` congela a lista de colunas no momento da criação — não acompanha `ALTER TABLE ADD COLUMN` feito depois. `rain_peak_3h` (012) e `rain_source` (015) foram adicionadas à `risk_scores` *depois* da view existir e ficaram de fora dela silenciosamente até a 020 recriá-la.
- **Não usar em `JOIN`s com filtro (ex: bbox de viewport)** — sem `WHERE`, o planner é forçado a des-duplicar a `risk_scores` inteira antes de aplicar qualquer filtro externo. Pra esse caso, usar `LEFT JOIN LATERAL (... limit 1)`.

## Índices relevantes

- `neighborhoods_centroid (centroid_lat, centroid_lng)` — filtro por bbox de viewport.
- `neighborhoods_city_id (city_id)` — join bairro↔cidade sem seq scan.
- `cities_lat_lng (lat, lng)` — filtro por bbox.
- `city_risk_summary_lat_lng (lat, lng)`.
- `municipalities_centroid (centroid_lat, centroid_lng)`.
- `risk_scores_neighborhood_time (neighborhood_id, calculated_at desc)`.
- `merge_cache_grid (grid_lat, grid_lng)`.

## RLS

- **Leitura pública** (`select using (true)`): `cities`, `neighborhoods`, `risk_scores`, `risk_events`, `tide_cache`, `weather_cache`, `merge_cache`, `historical_events`, `municipalities`.
- **Leitura pública condicional**: `user_reports` — só `status='active'` (`reports_owner_read`, migração 028, dá ao dono acesso aos próprios relatos independente do status, pra listar em `/perfil`).
- **Escrita anônima permitida, leitura restrita/nenhuma**: `user_suggestions` (`suggestions_anyone_insert` + `suggestions_owner_read` — só o autor vê a própria sugestão), `user_reports` (`reports_anyone_insert` + `reports_owner_update`).
- **Sem policy de leitura nenhuma** (RLS habilitado, mas nenhuma policy de select — inacessível via REST pra qualquer chamador client-side): `report_reactions` desde a correção do achado crítico C1 da auditoria de segurança (a policy `reactions_public_read` expunha `user_id`/`ip_hash` de qualquer usuário publicamente — ver [Security](Security)).
- **Linha própria** (`auth.uid()`): `user_favorites` (leitura e escrita), `notifications` (só leitura).
- **RLS ativado sem nenhuma policy**: `city_risk_summary`, `system_locks` e `cron_run_stats` — ficam inacessíveis pro client Supabase do browser (não precisam de policy pública porque só são lidas/escritas server-side, via pool `pg` direto que bypassa RLS).

## Retenção do histórico

- Últimas 24h: granularidade horária (bruta).
- 2 semanas: agregado por hora.
- Além disso: agregado por dia (via `pg_cron`).

## Migrações (001 a 030)

| # | Arquivo | O que faz |
|---:|---|---|
| 001 | `001_schema.sql` | Schema inicial: `cities`, `neighborhoods`, `risk_scores`, `risk_events`, `tide_cache`, `weather_cache`, `user_favorites`, `notifications` |
| 002 | `002_seed_cities.sql` | Seed inicial das cidades foco |
| 003 | `003_rls.sql` | RLS (leitura pública nas tabelas principais) |
| 004 | `004_retention.sql` | Política de retenção do histórico via `pg_cron` |
| 005 | `005_historical_events.sql` | Tabela `historical_events` |
| 006 | `006_realtime.sql` | Habilita Realtime (replicação lógica) em `risk_scores` |
| 007 | `007_neighborhoods_unique.sql` | Unique constraint em `neighborhoods (city_id, name)` — reprocessar bairros vira idempotente, sem apagar/recriar IDs |
| 008 | `008_latest_risk_scores_view.sql` | View `latest_risk_scores` |
| 009 | `009_weather_cache_grid.sql` | `weather_cache` por célula geográfica (`lat`/`lng`), não mais por cidade inteira |
| 010 | `010_name_source.sql` | Coluna `name_source` em `neighborhoods` |
| 011 | `011_rain_peak_3h.sql` | Coluna `rain_peak_3h` em `weather_cache` |
| 012 | `012_risk_scores_rain_peak_3h.sql` | Coluna `rain_peak_3h` em `risk_scores` |
| 013 | `013_merge_cache.sql` | Tabela `merge_cache` |
| 014 | `014_weather_cache_rain_source.sql` | Coluna `rain_source` em `weather_cache` |
| 015 | `015_risk_scores_rain_source.sql` | Coluna `rain_source` em `risk_scores` |
| 016 | `016_weather_cache_weather_source.sql` | Coluna `weather_source` em `weather_cache` (Open-Meteo → WeatherAPI) |
| 017 | `017_layered_fallback.sql` | Redefine `weather_source` pra "qual camada do fallback", não só "qual provedor" + tabela `cron_run_stats` |
| 018 | `018_system_locks.sql` | Tabela `system_locks` |
| 019 | `019_neighborhoods_centroid.sql` | `centroid_lat`/`centroid_lng` em `neighborhoods` + índice |
| 020 | `020_refresh_latest_risk_scores_view.sql` | Recria `latest_risk_scores` (corrige o congelamento de colunas) |
| 021 | `021_neighborhoods_geometry_simplified.sql` | Coluna `geometry_simplified` em `neighborhoods` |
| 022 | `022_city_risk_summary.sql` | Tabela `city_risk_summary` + índices `neighborhoods_city_id`/`cities_lat_lng` |
| 023 | `023_municipalities.sql` | Tabela `municipalities` (polígonos pros modos heatmap/município) |
| 024 | `024_drop_municipalities_geometry.sql` | Remove a coluna `geometry` (resolução plena) de `municipalities` — nunca lida pelo app, e inviabilizava o upload nacional (GeoJSON de 604MB) |
| 025 | `025_disable_old_retention.sql` | Desativa o downsampling de `risk_scores` via `pg_cron` da migração 004 — superado pelo arquivamento pro Backblaze B2, os dois faziam trabalho sobreposto e conflitante |
| 026 | `026_user_reports.sql` | Tabelas `user_reports` e `report_reactions` + RLS + Realtime |
| 027 | `027_user_suggestions.sql` | Tabela `user_suggestions` + RLS |
| 028 | `028_reports_owner_read.sql` | Policy `reports_owner_read` — dono vê os próprios relatos mesmo expirados/resolvidos (`/perfil`) |
| 029 | `029_fix_report_reactions_rls.sql` | Remove a policy `reactions_public_read` de `report_reactions` — corrige achado crítico de segurança (ver [Security](Security)) |
| 030 | `030_suggestions_ip_hash.sql` | Coluna `ip_hash` + índice em `user_suggestions` — habilita rate limit por IP |
