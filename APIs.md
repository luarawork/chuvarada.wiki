# Fontes de Dados e Integrações

## OpenWeatherMap

- Clima atual: `GET /data/2.5/weather?lat={lat}&lon={lng}&appid={key}&units=metric`
- Forecast 5 dias / 3h: `GET /data/2.5/forecast?...` (usado para somar chuva das últimas 72h)
- Normalização em `lib/openweathermap.ts`: `rain_1h`, `rain_3h`, `rain_72h`,
  `rain_intensity` (mm/h), `wind_speed` (km/h), `humidity`, `pressure`,
  `pressure_trend` (comparado com a leitura anterior em cache).
- Cache de 20 minutos por cidade em `weather_cache`.

## CPTEC/INPE — Maré

- URL base: `http://ondas.cptec.inpe.br/~rondas/mares/index.php?cod={tide_code}&mes={mes}&ano={ano}`
- Códigos por cidade: Salvador `40140`, Recife `30645`, Natal `30461`,
  Fortaleza `30340`, Maceió `30725`, Aracaju `30825`, João Pessoa `30540`,
  São Luís `30120`. Teresina não tem código (cidade não costeira).
- Scraping via `cheerio` em `lib/cptec.ts`, parseando a tabela HTML de
  dia/hora/altura.
- Cache mensal em `tide_cache`, renovado no início de cada mês.
- Fallback: se o CPTEC cair, usa o último cache disponível; se não houver
  cache algum, retorna nível neutro (0.5) com flag de "sem dado de maré".

## Cemaden

- Alertas e pluviômetros — referência para validação cruzada do modelo
  (não integrado como fonte de dados ainda).

## ANA / BHO

- Base Hidrográfica Ordinária (BHO), recorte Atlântico Nordeste Oriental.
- Processada por `scripts/process_bho.py`: filtra rios/canais principais,
  simplifica geometria e calcula distância de cada bairro ao corpo d'água
  mais próximo (normalizado 0–1).

## SRTM (NASA)

- Altimetria via GeoTIFF (SRTM), processada por `scripts/process_srtm.py`:
  calcula declividade (slope) em graus a partir do DEM, normaliza (0 = plano/
  maior risco, 1 = íngreme/menor risco) e agrega por bairro.

## Hidrografia municipal do Recife

- `scripts/process_hydro_recife.py` mescla a base municipal do Recife
  (mais precisa) com a BHO regional, dando prioridade ao dado local onde
  disponível.
