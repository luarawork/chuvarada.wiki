# Fontes de Dados e Integrações

## Open-Meteo (clima)
- Substituiu OpenWeatherMap em 19/07/2026
- Gratuito, sem chave de API
- Endpoint: https://api.open-meteo.com/v1/forecast
- Parâmetros: hourly=precipitation, past_days=3, forecast_days=1
- Dados: rain_1h, rain_peak_3h (max das últimas 3h), rain_72h (soma das 72h observadas), wind_speed, wind_direction, humidity, pressure
- Cache: 20 minutos por célula geográfica
- Rate limiting: contador interno de chamadas/hora, fallback para cache expirado
- Modo de desenvolvimento: WEATHER_CACHE_ONLY=true

## CPTEC/INPE (maré)
- Scraping HTML da tábua de marés da Marinha do Brasil
- URL: http://ondas.cptec.inpe.br/~rondas/mares/index.php?cod={codigo}&mes={MM}&ano={AA}
- Atenção: o ano deve ser passado com 2 dígitos (não 4) — bug do template do CPTEC
- Atenção: só responde de forma confiável via HTTP puro, não HTTPS
- Cache: mensal no Supabase (1 entrada por cidade por mês)
- Fallback: nível neutro 0,5 se CPTEC cair ou não tiver dado do mês
- 23 estações cobrem o Nordeste inteiro (de 51 no Brasil)
- Municípios sem estação própria usam a mais próxima (≤80km)
- Municípios a >80km de qualquer estação ficam sem tide_code

Códigos das estações principais:
- Salvador (BA): 40140
- Recife (PE): 30645
- Natal (RN): 30461
- Fortaleza (CE): 30340
- Maceió (AL): 30725
- Aracaju (SE): 30825
- João Pessoa/Cabedelo (PB): 30540
- São Luís (MA): 30120
- Luís Correia (PI): 30225
- Fernando de Noronha (PE): 30955

## ANA / BHO (hidrografia nacional)
- Geopackage nacional: geoft_bho_curso_dagua.gpkg (2,7GB, Brasil inteiro)
- NORDESTE_BBOX atual: (-49.5, -19.0, -31.5, -1.5)
- Bbox alargado em 19/07/2026 — bbox anterior (-45,-15,-35,-1) cortava oeste do MA, sul da BA, litoral leste de JP e Fernando de Noronha
- Complementado por hidrografia local onde disponível (Recife, Paraíba, Sergipe)

## IBGE / Setores Censitários 2022
- FTP: https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_de_setores_censitarios__divisoes_intramunicipais/censo_2022/setores/shp/{UF}/
- Campos: NM_MUN, NM_BAIRRO, NM_DIST, NM_SUBDIST
- Limitação: municípios pequenos do interior não têm NM_BAIRRO — pipeline usa NM_DIST como fallback (marcado com name_source='distrito')
- Codificação: mista UTF-8/Latin-1 entre estados — tratamento no pipeline

## NASA SRTM (altimetria)
- Via OpenTopography API: https://portal.opentopography.org/API/globaldem
- Resolução: ~30m (SRTMGL1)
- Cota: 50 chamadas/dia no plano gratuito
- Usado para calcular terrain_slope por bairro (declividade média dentro do polígono)

## Hidrografias locais
- Recife: Faixas Marginais dos Recursos Hídricos (Prefeitura do Recife / dados abertos)
- Paraíba: Drenagem Principal + Rios da Paraíba (AESA — geoportal.aesa.pb.gov.br)
- Sergipe: Hidrografia Sergipe (SERhidro/SEMAC — serhidro.semac.se.gov.br)
- Integração: max(hydro_proximity_bho, hydro_proximity_local) por bairro — nunca substitui, sempre complementa
