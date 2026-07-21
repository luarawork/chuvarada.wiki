# Stack Técnico

## Frontend
- Next.js 14 + TypeScript
- Tailwind CSS
- Leaflet.js + OpenStreetMap (CartoDB Dark Matter)
- Turf.js (análise geoespacial)
- Framer Motion (animações)
- Recharts (gráfico de histórico de score)
- next-pwa (Progressive Web App)

## Backend / Dados
- Supabase (PostgreSQL + Auth + Realtime + Storage)
- Cron job a cada hora (app/api/cron/update)
- Pool pg direto para inserts em lote

## Clima
- Open-Meteo (substituiu OpenWeatherMap em 19/07/2026)
- Motivo da troca: OpenWeatherMap não tem histórico no plano gratuito — rain_72h estava sendo calculado a partir de previsão futura, não de chuva observada real. Open-Meteo tem past_days com dado observado real e é gratuito sem chave de API.
- Busca por célula geográfica de ~10km (grade 0,1°, lib/grid.ts) — cidades pequenas (até 10 bairros) usam célula única no centro da cidade; só cidades grandes (Salvador, Recife, Natal etc.) têm sub-grade por bairro
- Só chama a Open-Meteo quando o MERGE mostra chuva significativa na célula ou o cache secundário (vento/umidade/pressão/rain_1h) venceu — 24h se seco, 3h se chuvoso; rain_72h/rain_peak_3h sempre vêm do MERGE, de graça, em todo ciclo
- Rate limiting interno: contador de chamadas/dia (9.200, reset à meia-noite UTC — a cota real do plano gratuito é 10.000/dia), fallback para cache expirado, modo WEATHER_CACHE_ONLY para desenvolvimento

## Maré
- CPTEC/INPE (scraping HTML da tábua oficial da Marinha do Brasil)
- lib/cptec.ts via cheerio
- Cache mensal no Supabase
- Fallback para nível neutro (0,5) se CPTEC cair
- 91 municípios costeiros com tide_code (de 171 costeiros no total)
- Municípios a >80km de qualquer estação ficam sem tide_code (decisão deliberada)

## Pré-processamento
- Python + geopandas + rasterio + shapely + pyogrio
- Scripts em /scripts/
- Dados brutos em dados-brutos/ (fora do git para arquivos grandes)

## Deploy
- Plano futuro (Netlify cogitado)
