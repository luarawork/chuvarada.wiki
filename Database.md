# Banco de Dados

## Tabelas

**cities** — 1.794 municípios do Nordeste
- id, name, state, lat, lng, tide_code, data_level (full/partial/minimal), active

**neighborhoods** — 7.117 bairros/distritos
- id, city_id, name, geometry (GeoJSON), terrain_slope, hydro_proximity, is_coastal, name_source (bairro/subdistrito/distrito)
- name_source adicionado em 19/07/2026 para diferenciar bairros nomeados de distritos usados como fallback

**risk_scores** — série temporal de scores por bairro (atualizada a cada 20min)
- id, neighborhood_id, score, level (normal/attention/critical), rain_1h, rain_72h, rain_peak_3h, terrain_slope, hydro_proximity, tide_level, wind_speed, wind_direction, humidity, pressure, auto_critical, auto_critical_reason, calculated_at
- rain_peak_3h adicionado em 19/07/2026 (substitui rain_intensity)

**risk_events** — eventos notáveis (início/fim de períodos em determinado nível)
- id, neighborhood_id, level, peak_score, started_at, ended_at

**tide_cache** — cache mensal da tábua de marés por estação
- id, city_id, month, year, data (jsonb), cached_at

**weather_cache** — cache de clima por célula geográfica (~5km)
- id, city_id, rain_1h, rain_72h, rain_peak_3h, wind_speed, wind_direction, humidity, pressure, fetched_at

**user_favorites** — bairros salvos por usuário
- id, user_id (auth.users, nullable), neighborhood_id

**notifications** — histórico de notificações push
- id, user_id, neighborhood_id, level, message, sent_at

**historical_events** — eventos históricos para validação do modelo
- id, city_id, neighborhood_id (nullable), event_type, event_date, source, raw_data
- 55 eventos importados (precipitação extrema INMET, Salvador/Recife/Natal)

## RLS
- Leitura pública: cities, neighborhoods, risk_scores, risk_events, tide_cache, weather_cache
- Linha própria (auth.uid()): user_favorites, notifications

## Retenção do histórico
- Últimas 24h: granularidade de 20min (dado bruto)
- 2 semanas: agregado por hora
- Além disso: agregado por dia (via pg_cron)
