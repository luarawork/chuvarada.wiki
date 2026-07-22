# Banco de Dados

## Tabelas

**cities** — 4.653 municípios (16 estados)
- `id`, `name`, `state`, `lat`, `lng`, `tide_code`, `data_level` (full/partial/minimal), `active`
- **Nota sobre `data_level` e granularidade natural do Censo** (21/07/2026): 384 municípios têm `name_source='bairro'` por granularidade natural do Censo 2022, sem processamento adicional de hidrografia local ou maré. Foram mantidos em `data_level='minimal'` porque a granularidade de bairro por si só não justifica upgrade — o critério é qualidade dos dados de risco, não nomenclatura. Ver [Cobertura](Cobertura) pros 3 casos que de fato têm processamento local integrado (`partial`/`full`).

**neighborhoods** — 24.556 bairros/distritos/subdistritos
- `id`, `city_id`, `name`, `geometry` (GeoJSON, fonte original), `geometry_simplified` (GeoJSON simplificado, Douglas-Peucker ~100m — migração 021), `terrain_slope`, `hydro_proximity`, `is_coastal`, `name_source` (bairro/subdistrito/distrito/setor), `centroid_lat`/`centroid_lng` (migração 019, indexado)
- `geometry_simplified` é o que os endpoints de viewport servem por padrão (via `coalesce`) — corta ~37% do payload sem distorcer visivelmente o bairro; `geometry` original fica preservada intacta.

**risk_scores** — série temporal de scores por bairro
- `id`, `neighborhood_id`, `score`, `level` (normal/attention/critical), `rain_1h`, `rain_72h`, `rain_peak_3h`, `rain_source`, `terrain_slope`, `hydro_proximity`, `tide_level`, `wind_speed`, `wind_direction`, `humidity`, `pressure`, `auto_critical`, `auto_critical_reason`, `calculated_at`
- Índice `risk_scores_neighborhood_time (neighborhood_id, calculated_at desc)` — usado tanto pela view `latest_risk_scores` quanto pelo `LEFT JOIN LATERAL` do endpoint de viewport.

**risk_events** — eventos notáveis (início/fim de períodos em determinado nível)
- `id`, `neighborhood_id`, `level`, `peak_score`, `started_at`, `ended_at`

**tide_cache** — cache mensal da tábua de marés por estação
- `id`, `city_id`, `month`, `year`, `data` (jsonb), `cached_at`

**weather_cache** — cache de clima por célula geográfica (~10km)
- `id`, `city_id`, `lat`, `lng`, `rain_1h`, `rain_72h`, `rain_intensity`, `rain_peak_3h`, `rain_source`, `weather_source`, `wind_speed`, `wind_direction`, `humidity`, `pressure`, `fetched_at`

**merge_cache** — cache da precipitação MERGE/CPTEC por célula geográfica (migração 013)
- `id`, `lat`, `lng`, `rain_72h`, `rain_peak_3h`, `fetched_at`

**system_locks** — locks de execução (migração 018)
- `key` (ex: `cron_running`), `locked_at` — protege contra 2 disparos simultâneos do cron e contra a race condition entre `fetch_merge_cptec.py` e `/api/cron/update`

**city_risk_summary** — agregado por cidade pro modo "pontos" no zoom-out (migração 022)
- `city_id`, `name`, `state`, `lat`, `lng`, `data_level`, `max_score`, `worst_level`, `critical_count`, `attention_count`, `last_updated`, `refreshed_at`
- **Tabela real**, não view — mantida pelo próprio cron (`upsertCityRiskSummary`, chamada logo depois de gravar `risk_scores` de cada cidade, já com o resultado em memória). Medido com `EXPLAIN ANALYZE` que calcular esse agregado ao vivo por request levava 1 a 3 segundos mesmo com índice — inviável pra manter o mapa interativo.

**user_favorites** — bairros salvos por usuário
- `id`, `user_id` (auth.users, nullable), `neighborhood_id`

**notifications** — histórico de notificações push
- `id`, `user_id`, `neighborhood_id`, `level`, `message`, `sent_at`
- Schema existe, UI e lógica de envio ainda não implementadas.

**historical_events** — eventos históricos para validação do modelo
- `id`, `city_id`, `neighborhood_id` (nullable), `event_type`, `event_date`, `source`, `raw_data`
- 55 eventos importados (precipitação extrema INMET, Salvador/Recife/Natal).

## Views

**latest_risk_scores** (migração 008, recriada na 020)
- `select distinct on (neighborhood_id) * from risk_scores order by neighborhood_id, calculated_at desc`
- **Bug corrigido em 21/07/2026**: uma view `select *` congela a lista de colunas no momento da criação — não acompanha `ALTER TABLE ADD COLUMN` feito depois na tabela base. `rain_peak_3h` (migração 012) e `rain_source` (migração 015) foram adicionadas à `risk_scores` *depois* da view existir, e ficaram de fora dela silenciosamente até a migração 020 recriar a view.
- **Não usar em `JOIN`s de request com filtro (ex: bbox de viewport)** — sem `WHERE`, o planner do Postgres é forçado a des-duplicar a tabela `risk_scores` inteira antes de aplicar qualquer filtro externo (~220ms/188 mil buffer hits medido pra devolver só 124 bairros). Pra esse caso, usar `LEFT JOIN LATERAL (select * from risk_scores where neighborhood_id = n.id order by calculated_at desc limit 1)` — vira um nested loop que só busca o score de cada linha já filtrada (~7ms pro mesmo resultado).

## Índices relevantes

- `neighborhoods_centroid (centroid_lat, centroid_lng)` — filtro por bbox de viewport.
- `neighborhoods_city_id (city_id)` — join bairro↔cidade sem seq scan.
- `cities_lat_lng (lat, lng)` — filtro por bbox pro modo cidade.
- `city_risk_summary_lat_lng (lat, lng)`.
- `risk_scores_neighborhood_time (neighborhood_id, calculated_at desc)`.

## RLS
- Leitura pública: `cities`, `neighborhoods`, `risk_scores`, `risk_events`, `tide_cache`, `weather_cache`, `merge_cache`, `city_risk_summary`
- Linha própria (`auth.uid()`): `user_favorites`, `notifications`
- Acesso server-side (cron, scripts de backfill) via pool `pg` direto, bypassando RLS — não há `SUPABASE_SERVICE_ROLE_KEY` configurada; as tabelas de escrita não têm policy de insert/update pra `anon`.

## Retenção do histórico
- Últimas 24h: granularidade bruta (a cada hora, desde a migração do cron pra 1h)
- 2 semanas: agregado por hora
- Além disso: agregado por dia (via `pg_cron`)

## Migrações (001 a 022)

| # | O que faz |
|---:|---|
| 001 | Schema inicial (`cities`, `neighborhoods`, `risk_scores`, `risk_events`, `tide_cache`, `weather_cache`) |
| 002 | Seed inicial de cidades |
| 003 | RLS |
| 004 | Política de retenção do histórico |
| 005 | `historical_events` |
| 006 | Realtime (replicação lógica em `risk_scores`) |
| 007 | Unique constraint em `neighborhoods (city_id, name)` |
| 008 | View `latest_risk_scores` |
| 009 | `weather_cache` por grade geográfica |
| 010 | `name_source` |
| 011 | `rain_peak_3h` em `weather_cache` |
| 012 | `rain_peak_3h` em `risk_scores` |
| 013 | `merge_cache` |
| 014 | `rain_source` em `weather_cache` |
| 015 | `rain_source` em `risk_scores` |
| 016 | `weather_source` em `weather_cache` |
| 017 | Suporte ao fallback em camadas |
| 018 | `system_locks` |
| 019 | `centroid_lat`/`centroid_lng` em `neighborhoods` + índice |
| 020 | Recria `latest_risk_scores` (corrige o congelamento de colunas) |
| 021 | `geometry_simplified` em `neighborhoods` |
| 022 | Índices `neighborhoods_city_id`/`cities_lat_lng` + tabela `city_risk_summary` |
