# Fontes de Dados e Integrações

## Status resumido

| Fonte | Status |
|---|---|
| MERGE/CPTEC (chuva acumulada/pico) | ✅ Ativo — principal em todo o país |
| Open-Meteo (clima secundário) | ✅ Ativo — camada 1 |
| WeatherAPI.com | ✅ Ativo — camada 2 (fallback de emergência) |
| CPTEC/maré | 🔴 **Inativo** — fallback neutro (0,5) |
| INMET (API horária) | ⛔ Não integrado — token necessário |
| ANA/BHO, IBGE, NASA SRTM | ✅ Ativo — base geográfica de todo o país |

## MERGE/CPTEC (precipitação — satélite + pluviômetros)
- Combina satélite (GPM/IMERG) e pluviômetros do INMET numa grade de ~10km, publicado pelo CPTEC/INPE.
- Fonte principal de `rain_72h` e `rain_peak_3h` em todo o país.
- `scripts/fetch_merge_cptec.py`, rodando a cada hora via GitHub Actions, grava em `merge_cache`.
- Roda **antes** do cron de scores no mesmo workflow (`needs: update_merge`) — corrige uma race condition real descoberta no incidente de Natal (21/07/2026): rodar os dois em paralelo fazia parte dos bairros lerem célula já atualizada, parte lerem célula ainda não tocada nessa rodada.
- Dificuldade encontrada: um quadrante do Maranhão baixou truncado uma vez (HTTP 200 mas arquivo cortado) — corrigido com validação completa do raster antes de mesclar.

## Open-Meteo (clima secundário, camada 1)
- Gratuito, sem chave de API.
- Endpoint: `https://api.open-meteo.com/v1/forecast`
- Parâmetros: `hourly=precipitation`, `past_days=3`, `forecast_days=1`
- Dados: `rain_1h`, `rain_peak_3h`/`rain_72h` (comparados com o MERGE via `getBestRainData()`, usa o maior valor), vento, umidade, pressão
- **Histórico de posição na arquitetura**: substituiu a OpenWeatherMap em 19/07 (plano gratuito da OpenWeatherMap não tinha endpoint de histórico — `rain_72h` vinha de previsão futura, não de chuva observada). Foi rebaixada para reserva em 21/07 numa tentativa de migrar pra WeatherAPI.com, e **voltou a ser camada 1 no mesmo dia** — a cota real (10.000/dia) é maior que o plano gratuito da WeatherAPI (3.333/dia), e o plano Business contratado da WeatherAPI só vale até 28/07/2026.
- Cache: TTL de 24h se a célula está seca, 3h se o MERGE mostra chuva ativa.
- Rate limiting: contador diário de chamadas, fallback pra cache expirado.
- Modo de desenvolvimento: `WEATHER_CACHE_ONLY=true`.

## WeatherAPI.com (camada 2 — fallback de emergência)
- Usada só quando a Open-Meteo falha ou esgota a cota do dia.
- Endpoint: `https://api.weatherapi.com/v1/forecast.json` (não `current.json` — só o `forecast.json` devolve a série horária necessária pra `rain_intensity`).
- Precisa de `WEATHERAPI_KEY` configurada.
- Quando ativa, `rain_72h`/`rain_peak_3h` vêm direto do MERGE (ou do cache, se o MERGE também estiver indisponível) — a WeatherAPI não tem uma janela de 72h sem custo extra de chamadas.

## CPTEC/INPE (maré) — **INATIVO**
- Scraping HTML da tábua de marés da Marinha do Brasil.
- URL: `http://ondas.cptec.inpe.br/~rondas/mares/index.php?cod={codigo}&mes={MM}&ano={AA}`
- **Status atual: fora do ar.** Confirmado por inspeção direta do HTML — não é mudança de layout quebrando o parser, a página retorna uma tabela genuinamente vazia pra qualquer estação/mês/ano testado, incluindo meses passados.
- Investigado como alternativa: o webservice estruturado antigo da Marinha foi descontinuado em 2018. A fonte real hoje é um PDF anual por estação (`marinha.mil.br/chm/.../tabua_{ano}_0.pdf`), tecnicamente parseável via `pdfplumber` (testado com um exemplo de 2023) — mas as páginas de listagem necessárias pra descobrir a URL de cada estação pro ano corrente retornam 403 (WAF), e o padrão de URL de anos anteriores não se estende a 2026 (404).
- **Decisão**: formalizar o fallback neutro (0,5) em vez de investir agora na integração com o PDF. `EMPTY_TIDE_RETRY_HOURS=24` evita bater no endpoint morto a cada ciclo de cron por cidade costeira.
- Cache: mensal no Supabase (1 entrada por cidade por mês, quando havia dado).
- 110 municípios costeiros têm `tide_code` cadastrado (de 292 costeiros no total, 37,7%).
- Municípios a >80km de qualquer estação ficam sem `tide_code` (decisão deliberada, distinta da falta de dado por fonte fora do ar).

Códigos das estações principais (Nordeste): Salvador/BA 40140, Recife/PE 30645, Natal/RN 30461, Fortaleza/CE 30340, Maceió/AL 30725, Aracaju/SE 30825, João Pessoa/Cabedelo/PB 30540, São Luís/MA 30120, Luís Correia/PI 30225, Fernando de Noronha/PE 30955.

## ANA / BHO (hidrografia nacional)
- Geopackage nacional: `geoft_bho_curso_dagua.gpkg` (2,7GB, Brasil inteiro, 2.751.685 feições).
- Cobre todos os 16 estados atuais.
- `process_bho.py` reescrito para usar **STRtree** (índice espacial do shapely) em vez de `unary_union` + loop — a abordagem antiga não terminou em 64 minutos pra Sul/Sudeste.
- Complementado por hidrografia local onde disponível (Recife, Sergipe — Paraíba baixada, ainda não integrada).

## IBGE / Setores Censitários 2022
- FTP: `https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_de_setores_censitarios__divisoes_intramunicipais/censo_2022/setores/shp/{UF}/`
- Campos: `NM_MUN`, `NM_BAIRRO`, `NM_DIST`, `NM_SUBDIST`
- Limitação: municípios pequenos não têm `NM_BAIRRO` — pipeline usa `NM_DIST` como fallback (`name_source='distrito'`). Afeta ~46% dos registros nacionais, incluindo São Paulo, Campinas e Sorocaba especificamente (confirmado também no GeoSampa — nem o portal da própria Prefeitura de SP tem bairro pra consulta programática).
- Codificação mista UTF-8/Latin-1 entre estados — tratamento no pipeline.

## NASA SRTM (altimetria)
- Via OpenTopography API: `https://portal.opentopography.org/API/globaldem`
- Resolução: ~30m (SRTMGL1)
- Cota: 50 chamadas/dia no plano gratuito — esgotada durante a expansão nacional, contornada processando em quadrantes/lotes ao longo de vários dias.
- Usado para `terrain_slope` por bairro (declividade média dentro do polígono).

## Hidrografias locais

| Fonte | Status |
|---|---|
| Recife — Faixas Marginais dos Recursos Hídricos (Prefeitura) | ✅ Integrada |
| Sergipe — SERhidro/SEMAC | ✅ Integrada |
| Paraíba — AESA (Drenagem Principal + Rios da Paraíba) | ⛔ Identificada, não integrada |
| Ceará — IPECE/IDE-CE | ⛔ Identificada, não integrada |

- **Recife**: `process_hydro_recife.py` combina com a BHO regional (prioriza dado local, completa com BHO numa vizinhança de ~11km). Integrada.
- **Sergipe**: `process_hydro_sergipe.py` combina com a BHO via `max()` por bairro, nunca substitui. Integrada — estado inteiro, não só Aracaju.
- **Paraíba (AESA)**: baixada, mas **nunca gerou UPDATE em `hydro_proximity`** — o cruzamento com a BHO nacional (já com 100% de cobertura em PB) não foi concluído. Fica como melhoria de precisão futura, não como correção de lacuna.
- **Ceará (IPECE)**: **geoportal inacessível durante toda a tentativa** — nunca chegou a ser baixada. Sem fonte alternativa avaliada com sucesso até hoje.

## Bairros municipais
- **Aracaju (SE)**: MapAju/SIUGWEB — obtido, geoportal oficial ativo, exportação direta. Geometria oficial de bairro real, não setor censitário.
- **Teresina (PI) e João Pessoa (PB)**: tentados, bloqueados por WAF/JS nos respectivos portais municipais.
- **São Luís (MA)**: GISMaps, baixado com limitação de acesso comercial.

## Investigadas e descartadas
- **BRAMS/CPTEC**: ciclo de publicação de 1x/dia, regressão frente à Open-Meteo/MERGE.
- **INMET (API horária)**: exige token de acesso, processo burocrático não resolvido nesta fase.
- **NASA GPM IMERG direto**: requer conta NASA Earthdata — o MERGE já entrega esse mesmo tipo de dado combinado com menos fricção.
- **Google Earth Engine**: requer conta Google + Earth Engine habilitado.
- **TideLevelAPI**: domínio morto.
- **S2ID (Defesa Civil)**: granularidade por município, não por bairro — não serve pra validar o modelo diretamente.

## Metodologia de atribuição de `tide_code` por proximidade
Municípios costeiros sem estação própria recebem o código da estação mais próxima, desde que a distância seja ≤80km. Um bug no script de atribuição gerou 77 atribuições incorretas numa rodada — revertidas e refeitas com referência às cidades-sede reais das estações. Municípios a mais de 80km de qualquer estação ficam deliberadamente sem `tide_code` — considerado que um dado de baixa confiança seria pior que a ausência de dado.
