# Modelo de Risco

## Variáveis e pesos

| Variável | Peso | Normalização | Fonte |
|---|---:|---|---|
| rain_peak_3h — pico de chuva nas últimas 3h | 25% | 0mm/h→0, 10mm/h→0,5, 30mm/h→1,0 | Open-Meteo |
| rain_1h — chuva na última hora | 20% | 0mm→0, 25mm→0,5, 50mm→1,0 | Open-Meteo |
| rain_72h — chuva acumulada em 72h | 20% | 0mm→0, 50mm→0,5, 100mm→1,0 | Open-Meteo |
| terrain_slope — declividade do terreno | 15% | pré-processado (0=plano/risco maior, 1=íngreme/risco menor) | NASA SRTM |
| hydro_proximity — proximidade a rio/canal | 12% | pré-processado (0=longe, 1=próximo) | ANA/BHO + local |
| tide_level — nível de maré | 8% | 0 a 1 (só onde há tide_code) | CPTEC/Marinha |

## Por que rain_peak_3h em vez de rain_intensity

rain_intensity capturava só o valor no instante exato em que o cron rodava.
Picos de chuva convectiva tropical costumam durar menos de 20 minutos — o intervalo entre execuções do cron.
rain_peak_3h resolve isso pegando o máximo horário das últimas 3 horas: um pico que já passou ainda pesa no risco.
Implementado em 19/07/2026 (commit 1d5e28a).

## Limiares

- Normal:  score < 0,30
- Atenção: score 0,30 – 0,60
- Crítico:  score > 0,60

Limiares anteriores (até 19/07/2026): 0,40 / 0,70
Motivo do ajuste: evento real de chuva em Recife (bairro Nova Descoberta, rain_72h=56,74mm) gerou score 0,380 — classificado como "normal" com os limiares antigos. Recalibrado após observação em produção.

## Regras de crítico automático

Independente do score, o bairro entra diretamente em crítico se:
1. rain_1h > 50mm — chuva extrema na última hora
2. tide_level > 0,8 E rain_3h > 20mm E bairro costeiro E município com tide_code
3. rain_72h > 100mm E rain_1h > 0 — solo saturado recebendo qualquer chuva nova

## Maré condicional

Quando city.tide_code IS NULL, a variável de maré é excluída e seu peso de 8%
redistribuído proporcionalmente entre as outras 5 variáveis:
- rain_peak_3h: 25% → 27,2%
- rain_1h: 20% → 21,7%
- rain_72h: 20% → 21,7%
- terrain_slope: 15% → 16,3%
- hydro_proximity: 12% → 13,0%

## Limitações honestas

- Sem dados de bueiros ou galerias pluviais — não disponíveis publicamente em nenhuma capital nordestina
- Para municípios do interior, o "bairro" pode ser um distrito administrativo inteiro (limitação do Censo 2022)
- rain_peak_3h e rain_72h são estimativas de modelo numérico meteorológico, não medições físicas por pluviômetro
- A validação histórica do modelo (tabela historical_events) existe mas não tem eventos datados por bairro suficientes para uma validação estatística robusta

## Validação

Teste sintético (19/07/2026):
- rain_1h=40, rain_72h=80, rain_peak_3h=15, terrain_slope=0.3, hydro_proximity=0.8, tide_level=0.6
- Score calculado: 0,743 → crítico ✅

Caso real (Nova Descoberta/Recife, 19/07/2026):
- rain_72h=56,74mm, rain_1h=0 (chuva já havia parado no momento do cron)
- Score: 0,342 → atenção com limiares novos ✅
