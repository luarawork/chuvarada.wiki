# Banco de Dados

Supabase (Postgres gerenciado). Todas as tabelas com escrita em lote (upload de bairros, cron) são acessadas via pool `pg` direto, que bypassa RLS. Existe também uma `SUPABASE_SERVICE_KEY` (client admin do `supabase-js`), usada num único lugar: os endpoints internos de `/sugestoes`, pra ler/atualizar sugestões de qualquer usuário apesar da RLS restringir cada um às próprias — ver [Security](Security).

## Tabelas

### cities — 5.570 municípios (27 estados, Brasil inteiro)
`id`, `name`, `state`, `lat`, `lng`, `tide_code`, `data_level` (full/partial/minimal), `active`, `created_at`, `tide_station_id`/`tide_station_type`/`tide_station_distance_km` (migração 038 — estação do TideCheck atribuída à cidade, ver abaixo)

Critério de `data_level` (sem mudança na expansão pra Centro-Oeste/Norte):
- **full** (3): Salvador, Recife, Natal — bairro real + hidrografia municipal própria combinada com a BHO nacional.
- **partial** (167): hidrografia local/regional real e integrada (não só identificada) — Aracaju (MapAju) e os 71 municípios de Sergipe (SERhidro), os municípios costeiros marcados nas expansões anteriores, e 5 municípios costeiros do Norte (Macapá/Calçoene-AP, Afuá/Bragança/Soure-PA) que casaram bairro real + litoral no critério automático.
- **minimal** (5.400): só clima + SRTM + BHO nacional, sem refinamento local. Inclui todo o Centro-Oeste/Norte, onde além disso o modelo tem a limitação estrutural de não capturar cheias sazonais de rio (ver [Cobertura](Cobertura)).

**Nota sobre granularidade natural do Censo**: 384 municípios têm `name_source='bairro'` por granularidade natural do Censo 2022, sem nenhum processamento adicional de hidrografia local ou maré. Foram mantidos em `data_level='minimal'` porque a granularidade de bairro por si só não justifica upgrade — o critério é qualidade dos dados de risco (hidrografia, maré), não nomenclatura. Ver [Cobertura](Cobertura) para os detalhes de cada caso realmente integrado.

### neighborhoods — 28.483 bairros/distritos/subdistritos
`id`, `city_id`, `name`, `name_source` (bairro/subdistrito/distrito), `geometry_simplified` (Douglas-Peucker ~100m, migração 021), `terrain_slope`, `hydro_proximity`, `is_coastal`, `centroid_lat`/`centroid_lng` (migração 019, indexado), `created_at`

- `name_source`: `bairro` = `NM_BAIRRO` real do Censo; `subdistrito`/`distrito` = fallback quando o município não tem bairro nomeado (aparece como "Área sem denominação oficial" na UI).
- A coluna `geometry` (resolução plena) foi removida na migração 032 — mesmo raciocínio da 024 em `municipalities`: nenhum endpoint lia o original diretamente (`/api/neighborhoods` já servia só `geometry_simplified`, com fallback via `coalesce` que também foi removido), então era só peso morto (confirmado 0 linhas com `geometry_simplified` nulo antes de dropar).

### risk_scores — série temporal de score por bairro
`id`, `neighborhood_id`, `score`, `level` (normal/attention/critical), `rain_1h`, `rain_72h`, `rain_intensity`, `rain_peak_3h` (migração 012), `rain_source` (migração 015), `terrain_slope`, `soil_moisture` (migração 044), `hydro_proximity`, `tide_level`, `wind_speed`, `wind_direction`, `humidity`, `pressure`, `auto_critical`, `auto_critical_reason`, `calculated_at`, `archived_at` (migração 045 — `NULL` até o archive subir a linha pro B2, ver [Arquitetura do Banco de Dados](https://github.com/luarawork/chuvarada/blob/main/docs/studies/arquitetura-banco.md))

Índice `risk_scores_neighborhood_time (neighborhood_id, calculated_at desc)` — usado tanto pela view `latest_risk_scores` quanto pelo `LEFT JOIN LATERAL` do endpoint de viewport.

### risk_events — eventos notáveis (início/fim de período num nível)
`id`, `neighborhood_id`, `level`, `peak_score`, `started_at`, `ended_at`, `confirmed`

### tide_cache — cache mensal da tábua de maré por cidade (CPTEC)
`id`, `city_id`, `month`, `year`, `data` (jsonb), `cached_at`

### tidecheck_cache — cache da série de maré prevista por cidade (TideCheck, migração 038)
`city_id` (chave primária), `station_id`, `station_type` (`uhslc`/`fes2022`), `height_min`, `height_max`, `time_series` (jsonb, ~961 pontos de 15 em 15min cobrindo ~10 dias), `fetched_at`, `series_ends_at`

Uma linha por cidade (upsert, não histórico) — diferente de `tide_cache`, guarda a série prevista inteira, não só a leitura do momento da busca. `getTideLevelCacheOnly`/`getTideLevel` (`lib/cptec.ts`) interpolam o nível "agora" a partir de `time_series` a cada leitura, sem chamar a API — só `app/api/cron/tide/route.ts` grava aqui. `series_ends_at` é o que o cron usa pra saber quais cidades precisam de reabastecimento (ver [Architecture](Architecture)).

### weather_cache — cache de clima por célula geográfica (~5km)
`id`, `city_id`, `lat`, `lng` (coordenada da célula, migração 009 — antes era 1 clima por cidade inteira), `rain_1h`, `rain_72h`, `rain_intensity`, `rain_peak_3h`, `rain_source`, `weather_source` (migração 013/017 — qual camada do fallback), `wind_speed`, `wind_direction`, `humidity`, `pressure`, `fetched_at`

### merge_cache — cache da precipitação MERGE/CPTEC por célula (~10km)
`id`, `lat`, `lng`, `grid_lat`, `grid_lng`, `rain_72h`, `rain_peak_3h`, `data_date`, `data_hour`, `is_near_neighborhood` (migração 034), `source`, `fetched_at`, `last_changed_at` (migração 037). Unique em `(grid_lat, grid_lng, data_date)`.

- `is_near_neighborhood`: marca se a célula fica perto de algum bairro real (ver `merge_cache_cells` abaixo) — usada pela retenção em 2 níveis do arquivamento (ver [Architecture](Architecture)).
- O `UPSERT` (`on conflict (grid_lat, grid_lng, data_date) do update ... where merge_cache.rain_72h is distinct from excluded.rain_72h or ...`) só reescreve a linha quando algum valor realmente muda — como o cron roda de hora em hora mas o produto MERGE DAILY só publica 1x/dia, a maioria das ~167 mil células do bbox nacional não muda de uma hora pra outra; a cláusula `WHERE` evita gerar tupla morta nesses casos (ver diagnóstico de bloat abaixo).
- `last_changed_at`: diferente de `fetched_at` (que também avança quando só `is_near_neighborhood` muda), só avança quando `rain_72h` OU `rain_peak_3h` mudam de verdade — sinal usado por `getBestRainData()` (`lib/weather.ts`) pra detectar célula estagnada mesmo com `fetched_at` "fresco" (ver [Architecture](Architecture) e [Score Model](Score-Model)).

### merge_cache_cells — quais células da grade MERGE ficam perto de um bairro real (migração 034)
`grid_lat`, `grid_lng` (chave primária composta), `is_near_neighborhood`

Populada a partir de `neighborhoods.centroid_lat/lng`, snapada pra grade nativa do MERGE (origem `-120.05`/`-60.05`, passo 0,1°) — a mesma fórmula usada em `app/api/cron/scores/emergency` pra achar bairros afetados por uma célula. Tabela pequena e estática (recriável rodando o `INSERT ... ON CONFLICT DO NOTHING` da migração de novo), consultada 1x por execução do `fetch_merge_cptec.py`.

### system_locks — locks de execução (migração 018)
`key`, `locked_at`, `locked_by`. Chaves em uso hoje:

| Chave | TTL | Protege |
|---|---|---|
| `merge_cache_write` | 30min | Escrita do `fetch_merge_cptec.py` — evita o cron de scores ler célula parcialmente atualizada (ver incidente de Natal, [Score Model](Score-Model)) |
| `scores_cron_running` | 20min | Cron A (`app/api/cron/scores/route.ts`) — evita 2 disparos simultâneos |
| `weather_cron_running` | 25min | Cron B (`app/api/cron/weather/route.ts`) |
| `tide_cron_running` | 25min | `app/api/cron/tide/route.ts` |
| `cron_running` | 15min | Só o cron único legado `/api/cron/update` (fallback manual depreciado, não roda em produção — ver [Architecture](Architecture)) |

Emergência (`app/api/cron/scores/emergency/route.ts`, recálculo em chuva intensa) usa o mesmo `scores_cron_running` da rota principal, com TTL próprio de 5min pra essa chamada específica.

### city_risk_summary — agregado por cidade pros modos heatmap/município (migração 022)
`city_id`, `name`, `state`, `lat`, `lng`, `data_level`, `max_score`, `worst_level`, `critical_count`, `attention_count`, `last_updated`, `refreshed_at`

**Tabela real**, não view — mantida pelo próprio cron logo depois de calcular o score de cada bairro de uma cidade (já com o resultado em memória). Medido com `EXPLAIN ANALYZE` que agregar isso ao vivo por request levava 1 a 3 segundos mesmo com índice — inviável pra manter o mapa interativo.

### municipalities — polígonos municipais pros modos heatmap/município (migração 023)
`id`, `city_id`, `name`, `state`, `geometry_simplified`, `centroid_lat`, `centroid_lng`, `created_at`

`geometry_simplified` com tolerância 0,02° — escolhida depois de medir que a tolerância original (0,005°) levava ~7,4s/7,7MB pra carregar o Brasil inteiro no modo heatmap; 0,02° cobre os 5.567 municípios com polígono casado em ~1,3s/3,2MB.

A coluna `geometry` (resolução plena) foi removida na migração 024 — nunca era lida em lugar nenhum do app (só `geometry_simplified`, ver `app/api/municipalities/route.ts`), e pra malha nacional inteira ela sozinha gerava um GeoJSON de 604MB que estourava o limite de string do Node no upload. Peso morto real, não só contorno de limite.

**Achado de bloat de TOAST (10/08/2026)**: `pg_total_relation_size` reportava 163MB pra essa tabela, mas o dado lógico real (`sum(pg_column_size(municipalities.*))`) era só 3,2MB — os ~160MB eram bloat de TOAST (versões antigas das linhas, geradas por reprocessamentos anteriores de `geometry_simplified`) nunca recuperado pelo autovacuum. `pg_stat_user_tables.n_dead_tup` não capturava isso (só 527 linhas mortas reportadas, 9,5% — a métrica de dead tuple do Postgres é sobre a tabela principal, não sobre os chunks de TOAST). `VACUUM FULL municipalities` recuperou o espaço em segundos: 163MB → 5,34MB. Ver [Arquitetura do Banco de Dados](https://github.com/luarawork/chuvarada/blob/main/docs/studies/arquitetura-banco.md) pro relato completo do diagnóstico.

### user_favorites — bairros salvos por usuário
`id`, `user_id` (`auth.users`), `neighborhood_id`

### notifications — histórico de notificações push (schema legado, não usado)
`id`, `user_id`, `neighborhood_id`, `level`, `message`, `sent_at`. Criada no schema inicial (migração 001) como histórico de notificações — nenhum código escreve ou lê essa tabela hoje. O envio de push implementado (ver `push_subscriptions` abaixo) não grava histórico, só dispara via Web Push API. Candidata a remoção ou a virar o histórico de fato num trabalho futuro — ver [Roadmap](Roadmap).

### push_subscriptions — subscriptions de push por usuário (migração 036)
`id`, `user_id` (`auth.users`), `endpoint` (unique), `p256dh`, `auth` (chaves de encriptação da subscription do browser), `neighborhood_ids` (uuid[], quais bairros favoritos notificar), `notify_on_attention`, `notify_on_critical` (booleans), `created_at`, `updated_at`

- Índice GIN em `neighborhood_ids` — usado pela query `where neighborhood_ids @> array[$1]::uuid[]` em `/api/push/send` (ver [APIs](APIs)).
- RLS: policy `push_sub_owner`, restringe cada usuário à própria subscription (`auth.uid() = user_id`).
- `endpoint` único: um `upsert` (`on conflict (endpoint) do update`) evita duplicar a subscription do mesmo browser/dispositivo.

### historical_events — eventos históricos para validação do modelo
`id`, `city_id`, `neighborhood_id` (sempre `null` hoje), `event_type`, `event_date`, `source`, `raw_data`, `created_at`. 55 eventos importados (precipitação extrema INMET, Salvador/Recife/Natal) — granularidade de cidade, não de bairro (o S2ID não tinha eventos de alagamento datados por bairro).

### user_reports — relatos de alagamento feitos por usuários (migração 026)
`id`, `lat`/`lng`, `neighborhood_id`, `city_id`, `severity` (leve/moderado/grave), `description`, `user_id` (nulo se anônimo), `is_anonymous`, `ip_hash`, `confirmations`/`denials`, `status` (active/resolved/expired/removed), `resolved_at`, `model_score`/`model_level`/`model_rain_72h`/`model_rain_peak_3h` (contexto do modelo no momento do relato, pra cruzamento futuro — ver `/analise`), `created_at`, `expires_at`, `app_version`, `user_agent`.

Realtime habilitado (`postgres_changes` em INSERT/UPDATE) — é o que faz o mapa atualizar sem refresh quando alguém cria ou reage a um relato.

### report_reactions — confirmações/negações de relatos por outros usuários (migração 026)
`id`, `report_id`, `user_id` (nulo se anônimo), `ip_hash`, `reaction` (confirm/deny), `created_at`. Unique em `(report_id, user_id)` e `(report_id, ip_hash)` — 1 reação por pessoa por relato.

### user_suggestions — sugestões enviadas pelo modal compartilhado (migração 027, `ip_hash` na 030)
`id`, `user_id` (nulo se anônimo), `type` (bug/feature/data/coverage/other), `description`, `contact_email`, `status` (open/in_review/resolved — migração 031, renomeado de open/reviewing/closed pra bater com a página `/sugestoes`), `ip_hash`, `created_at`.

### cron_run_stats — estatísticas do ciclo mais recente do cron (migração 017, `cities_with_errors` na 043)
`id`, `total_cities`, `openmeteo_count`, `weatherapi_fallback_count`, `cache_emergency_count`, `neutral_fallback_count`, `cities_with_errors`, `completed_at`. Alimenta `GET /api/health` — os contadores de rate limit em memória do processo não sobrevivem a um cold start serverless, então esta tabela é a única fonte confiável em produção pra saber a distribuição de fontes de clima do ciclo mais recente.

`cities_with_errors` (migração 043) — antes só existia na resposta JSON do request do Cron B, invisível pra qualquer diagnóstico via banco. Conta quantas cidades caíram no `catch` do loop de atualização de clima (erro em `groupNeighborhoodsByCell` ou `getWeatherForPoint`) numa rodada — persistir isso permite detectar, via SQL, um subconjunto de cidades que está sendo selecionado e tentado todo ciclo mas nunca de fato processado, sem precisar de acesso a log de produção.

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

- **Leitura pública** (`select using (true)`): `cities`, `neighborhoods`, `risk_scores`, `risk_events`, `tide_cache`, `tidecheck_cache`, `weather_cache`, `merge_cache`, `historical_events`, `municipalities`.
- **Leitura pública condicional**: `user_reports` — só `status='active'` (`reports_owner_read`, migração 028, dá ao dono acesso aos próprios relatos independente do status, pra listar em `/perfil`).
- **Escrita anônima permitida, leitura restrita/nenhuma**: `user_suggestions` (`suggestions_anyone_insert` + `suggestions_owner_read` — só o autor vê a própria sugestão), `user_reports` (`reports_anyone_insert` + `reports_owner_update`).
- **Sem policy de leitura nenhuma** (RLS habilitado, mas nenhuma policy de select — inacessível via REST pra qualquer chamador client-side): `report_reactions` desde a correção do achado crítico C1 da auditoria de segurança (a policy `reactions_public_read` expunha `user_id`/`ip_hash` de qualquer usuário publicamente — ver [Security](Security)).
- **Linha própria** (`auth.uid()`): `user_favorites` (leitura e escrita), `notifications` (só leitura).
- **RLS ativado sem nenhuma policy**: `city_risk_summary`, `system_locks` e `cron_run_stats` — ficam inacessíveis pro client Supabase do browser (não precisam de policy pública porque só são lidas/escritas server-side, via pool `pg` direto que bypassa RLS).

## Retenção do histórico

O downsampling original via `pg_cron` (migração 004: horária → agregado por hora após 2 semanas → agregado por dia depois disso) foi **desativado na migração 025** — superado pelo arquivamento pro Backblaze B2 (ver abaixo), que cobre o mesmo objetivo (não deixar `risk_scores` crescer sem limite) sem downsampling: o dado granular vai pro B2 intacto em vez de virar agregado no próprio Postgres. Manter os dois ativos ao mesmo tempo era trabalho sobreposto e conflitante.

## Arquivamento pro Backblaze B2

`scripts/archive_to_b2.ts` (rodado diariamente pela Action `archive-history.yml`) move pro B2 e apaga do Supabase 4 tabelas, cada uma com sua própria janela de retenção:

| Tabela | Retenção no Supabase | Critério | Arquivado no B2? |
|---|---|---|---|
| `risk_scores` | 24h (era 48h até 10/08/2026) | `calculated_at` | Sim |
| `merge_cache` (perto de bairro) | 4 dias | `is_near_neighborhood = true` | Sim |
| `merge_cache` (longe de bairro) | 1 dia | `is_near_neighborhood = false` | **Não** (deleção direta, ver abaixo) |
| `weather_cache` | 24h (preserva a leitura mais recente de cada cidade mesmo se mais velha) | `fetched_at` | Sim |
| `cron_run_stats` | 14 dias | `completed_at` | Sim |

`risk_scores` reduzida de 48h pra 24h depois de um episódio de banco perto do limite gratuito — `ARCHIVE_CUTOFF_HOURS` (`scripts/archive_to_b2.ts`) precisa ficar sincronizado com o mesmo valor em `app/api/history/route.ts`, que usa o mesmo corte pra decidir se um pedido de histórico lê do Supabase (recente) ou do B2 (arquivado). Ver [Arquitetura do Banco de Dados](https://github.com/luarawork/chuvarada/blob/main/docs/studies/arquitetura-banco.md) pro raciocínio completo por trás do número.

**`merge_cache` "longe de bairro" (far) parou de ser arquivado (19/08/2026)** — tentativa de subir pro B2 nunca teve backup real apesar do código tentar (achado: 94.261 linhas de um dia com 0 bytes no arquivo correspondente, enquanto near do mesmo período tinha cobertura completa; causa raiz não determinada). Como far nunca entra no cálculo de score, a decisão foi parar de tentar e deletar direto pelo corte de retenção (`deleteFarMergeCache`) — ver estudo completo.

**`archived_at` em `risk_scores` (migração 045)** — antes, saber se uma linha já tinha sido arquivada exigia reler o arquivo do B2 inteiro; com o backlog não drenando (284.830 linhas presas em 18/08), isso virava releitura repetida do mesmo lote gigante a cada execução, contribuindo pro egress de 20GB/mês identificado nessa época. Agora a seleção do Postgres já é `WHERE archived_at IS NULL`, marca a coluna após o upload, e um passo separado (`deleteArchivedRiskScores`) apaga o que já foi arquivado — resiliente a falha no meio da execução.

Cada tabela é particionada em arquivos por data (ou por mês, no caso de `cron_run_stats`) no B2 — a escrita sempre lê o arquivo existente e faz merge antes de regravar (nunca sobrescreve direto), evitando perder o que já tinha sido arquivado em rodadas anteriores. Arquivos com mais de 1 ano no B2 são apagados automaticamente pela mesma rotina.

**Sem teto fixo por execução**: `archiveRiskScores`/`archiveMergeCache` rodam em loop até não sobrar mais nada elegível pra arquivar, em vez de um `LIMIT` fixo por rodada — um teto fixo (10.000/estado pra `risk_scores`, 50.000 pra `merge_cache`) tinha ficado pequeno demais depois da cobertura nacional completa, deixando o backlog crescer silenciosamente mesmo com o job reportando sucesso todo dia (diagnóstico real: dado de `risk_scores` com 6 dias de idade ainda no Supabase, quando deveria ter no máximo 48h). `archiveRiskScores` também ganhou a mesma proteção de leitura-antes-de-gravar que `archiveMergeCache`/`archiveWeatherCache` já tinham — sem ela, uma segunda iteração do loop no mesmo dia sobrescrevia o arquivo do B2 em vez de fazer merge, perdendo o que a iteração anterior já tinha arquivado. Ao final de cada tabela, o script loga quantas linhas ainda restam acima do corte de retenção e emite aviso se passar de 10.000 — sinal de que o job não está dando conta do volume.

**Retenção em dois níveis do `merge_cache`**: o bbox nacional (~167 mil células a cada execução) inclui muita grade que nunca é lida por nenhum bairro real — só as células perto de um bairro (`merge_cache_cells`, ver acima) importam de fato pro cálculo de `rain_72h`/`rain_peak_3h`. Separar a retenção (4 dias perto, 1 dia longe) mantém o histórico útil sem pagar o custo de espaço da grade inteira.

## Manutenção manual de espaço

O plano gratuito do Supabase tem teto de 500MB. `scripts/maintenance.sql` documenta a rotina rodada quando o uso se aproxima do limite: medir tamanho por tabela, rodar o arquivamento acima, `DELETE` do que sobrar fora da janela de retenção, e `VACUUM FULL` nas tabelas de maior churn (`merge_cache`, `risk_scores`, `weather_cache`). `VACUUM` comum só marca espaço como reutilizável para os próximos inserts — não encolhe o arquivo em disco; só `VACUUM FULL` faz isso de verdade (com custo de um lock exclusivo na tabela durante a operação). Uma função RPC (`get_db_size()`, migração 035) expõe o tamanho atual por tabela via REST, consultada diariamente pela Action `monitor-health.yml` (ver [Architecture](Architecture)).

**Detecção de bloat agora é automática**: `scripts/python/monitor_health.py` (rodado pela mesma Action `monitor-health.yml`) consulta `pg_stat_user_tables` diariamente e alerta (🔴 issue no GitHub) quando alguma tabela passa de 50% de linhas mortas — adicionado depois do achado de `municipalities` (163MB de bloat de TOAST, ver acima) ter passado despercebido até um diagnóstico manual. A métrica de dead tuple do Postgres não cobre bloat de TOAST especificamente (só a tabela principal), então o monitor pode não pegar 100% dos casos — mas cobre o padrão mais comum (linha reescrita muitas vezes sem `VACUUM FULL`).

## Reprocessamento de centroides de distritos (agosto/2026)

**Problema:** centroide geométrico de distritos enormes
ficava centenas de km da população real.

**Solução:** centroide ponderado pela população usando
Agregados por Setores Censitários do Censo 2022 (IBGE).
Fonte: `{UF}_setores_CD2022.gpkg` (geoftp.ibge.gov.br).

**Resultado:**
- 10.542 distritos reprocessados
- WEIGHTED: 10.540 (centroide ponderado por população)
- GEOMETRIC_FALLBACK: 2 (áreas com população = 0)
- NO_MATCH: 0 (100% de match por nome normalizado)
- 4.522 com `hydro_proximity` recalculado (só os que mudaram
  de célula de grade ~10km, ver [Score Model](Score-Model))
- `terrain_slope` não foi reprocessado — o cálculo opera sobre
  o polígono do distrito (`geometry_simplified`), que não mudou,
  então o valor seria idêntico ao já armazenado

**Scripts:**
- `scripts/recalculate_district_centroids.js` (Node — sem
  Python real disponível no ambiente na hora, reimplementa
  a leitura de geometria GeoPackage/WKB e o centroide por
  área diretamente, ver `scripts/lib/wkb_centroid.js`)
- `scripts/python/process_bho_strahler.py` (`--ids-file`,
  usa o Python embutido do projeto — `PYTHON_EMBED_PATH`)
- `scripts/one-off/extract_changed_district_ids.py`

**Maior correção:** Tapauá/AM — 305km de deslocamento de
centroide, `hydro_proximity` 0,398 → 0,802.

Ver [design-principles.md](https://github.com/luarawork/chuvarada/blob/main/docs/design-principles.md) e `docs/reports/investigacao_distritos_bairros.md`.

## Migrações (001 a 045)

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
| 031 | `031_suggestions_status_values.sql` | Renomeia os valores de `status` em `user_suggestions` (open/reviewing/closed → open/in_review/resolved) pra bater com a página `/sugestoes` |
| 032 | `032_remove_raw_geometry.sql` | Remove a coluna `geometry` (resolução plena) de `neighborhoods` — mesmo raciocínio da 024, nunca lida pelo app |
| 034 | `034_merge_cache_retention.sql` | Tabela `merge_cache_cells` + coluna `is_near_neighborhood` em `merge_cache` — base da retenção em 2 níveis do arquivamento |
| 035 | `035_db_size_function.sql` | Função `get_db_size()` (`security definer`, `grant execute` pra `anon`) — tamanho do banco por tabela via REST, usada pelo monitoramento diário |
| 036 | `036_push_subscriptions.sql` | Tabela `push_subscriptions` + índice GIN em `neighborhood_ids` + RLS (`push_sub_owner`) |
| 037 | `037_merge_cache_stale_detection.sql` | Coluna `last_changed_at` em `merge_cache` + índice — base da salvaguarda contra MERGE estagnado (ver [Architecture](Architecture) e [Score Model](Score-Model)) |
| 038 | `038_tidecheck_cache.sql` | Colunas `tide_station_id`/`tide_station_type`/`tide_station_distance_km` em `cities` + tabela `tidecheck_cache` + RLS — integração com a API do TideCheck (ver [Architecture](Architecture)) |
| 039 | `039_explicit_deny_policies.sql` | Policy de negação explícita de RLS em `city_risk_summary`, `cron_run_stats`, `merge_cache_cells` e `system_locks` — comportamento (deny-all via REST) não muda, só deixa de depender implicitamente de "zero policies = nega" |
| 040 | `040_risk_scores_dedupe_constraint.sql` | Índice único `risk_scores_neighborhood_hour_uniq` + `ON CONFLICT DO NOTHING` no insert — corrige duplicatas causadas por lock TTL apertado demais pra execuções com banco lento |
| 041 | `041_security_revoke_functions.sql` | `REVOKE EXECUTE` de privilégios desnecessários em funções administrativas, `search_path` fixado — hardening pós-auditoria de segurança |
| 042 | `042_score_scale_update.sql` | Rescala o score de 0–1/3 níveis pra 1–10/5 níveis (Normal/Atenção/Moderado/Alto/Crítico) — ver [Score Model](Score-Model) |
| 043 | `043_cron_run_stats_errors.sql` | Coluna `cities_with_errors` em `cron_run_stats` — persiste um contador que antes só existia na resposta JSON do Cron B, dando visibilidade via SQL a cidades que falham silenciosamente todo ciclo |
| 044 | `044_weather_cache_soil_moisture.sql` | Coluna `soil_moisture` em `weather_cache` e `risk_scores` — 7ª variável do modelo (ver [Score Model](Score-Model)) |
| 045 | `045_risk_scores_archived_at.sql` | Coluna `archived_at` em `risk_scores` + índice parcial `risk_scores_not_archived_idx` — desacopla "já subi pro B2" de "já apaguei do Supabase" no archive, elimina releitura repetida do backlog |
