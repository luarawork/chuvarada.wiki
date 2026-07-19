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
- O catálogo completo do CPTEC (raspado direto da página, que só responde
  em HTTP puro — HTTPS moderno dá erro de protocolo) tem **51 estações em
  todo o Brasil, ~20 delas no Nordeste**. Não há mais códigos "escondidos"
  pra descobrir pesquisando — é o catálogo inteiro.
- **91 municípios cadastrados com `tide_code`** (2026-07-19), sendo:
  - **20 com estação real e direta** (a cidade É a estação): Salvador
    `40140`, Recife `30645`, Natal `30461`, Fortaleza `30340`, Maceió
    `30725`, Aracaju `30825`, João Pessoa/Cabedelo `30540`, São Luís
    `30120`, Ilhéus `40145`, Candeias `40135`, Madre de Deus `40118`,
    Tutóia `30140`, São Gonçalo do Amarante-CE (Pecém) `30337`, Ipojuca
    `30685`, Luís Correia `30225`, Areia Branca-RN `30407`, Guamaré
    `30443`, Macau `30445`, Barra dos Coqueiros `30810`, **Fernando de
    Noronha `30955`** (achado do diagnóstico de lacunas — estação própria
    no catálogo, nunca tinha sido cadastrada).
  - **70 por aproximação geográfica** (município costeiro sem estação
    própria, dentro de 80km de uma estação real — `scripts/assign_tide_by_proximity.js`).
    Metodologia: distância geodésica entre o centro do município e a
    cidade-sede de cada estação real (nunca entre municípios já
    aproximados entre si, pra não encadear erro).
  - Municípios costeiros a mais de 80km de qualquer estação ficam
    **intencionalmente sem `tide_code`** — forçar uma aproximação de baixa
    confiança seria pior do que não ter o dado. Nesse caso a variável de
    maré não entra no score (peso redistribuído entre as demais, ver
    `lib/score.ts`), em vez de usar um valor neutro fictício.
- Scraping via `cheerio` em `lib/cptec.ts`, parseando a tabela HTML de
  dia/hora/altura.
- Cache mensal em `tide_cache`, renovado no início de cada mês.
- Fallback: se o CPTEC cair, usa o último cache disponível. Se não houver
  `tide_code` (sem estação nas proximidades) ou nenhum cache disponível, a
  maré simplesmente não entra no cálculo do score — não retorna mais um
  nível neutro (0.5) fictício como antes.

## Cemaden

- Alertas e pluviômetros — referência para validação cruzada do modelo
  (não integrado como fonte de dados ainda).

## ANA / BHO

- Base Hidrográfica Ottocodificada (BHO) — geopackage nacional (2,9GB,
  `dados-brutos/ana/geoft_bho_curso_dagua.gpkg`), recortado por bbox no
  próprio `read_file` (bbox pushdown) pra não carregar o Brasil inteiro.
- Processada por `scripts/process_bho.py`: filtra rios/canais principais,
  simplifica geometria e calcula distância de cada bairro ao corpo d'água
  mais próximo (normalizado 0–1).
- `NORDESTE_BBOX` alargado em 2026-07-19 para `(-49.5, -19.0, -31.5, -1.5)`
  — o bbox anterior cortava os 4 lados da extensão real dos 9 estados
  (oeste do MA, sul da BA, e a borda leste — Fernando de Noronha e o
  litoral da própria capital João Pessoa). O geopackage fonte cobre o
  Brasil inteiro, então alargar não tem custo de qualidade.

## SRTM (NASA)

- Altimetria via GeoTIFF (SRTM), processada por `scripts/process_srtm.py`:
  calcula declividade (slope) em graus a partir do DEM, normaliza (0 = plano/
  maior risco, 1 = íngreme/menor risco) e agrega por bairro.

## Hidrografia municipal do Recife

- `scripts/process_hydro_recife.py` mescla a base municipal do Recife
  (mais precisa) com a BHO regional, dando prioridade ao dado local onde
  disponível.
