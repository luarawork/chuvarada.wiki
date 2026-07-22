# Modelo de Risco

## Variáveis e pesos

| Variável | Peso | Normalização | Fonte |
|---|---:|---|---|
| `rain_peak_3h` — pico de chuva nas últimas 3h | 25% | 0mm/h→0, 10mm/h→0,5, 30mm/h→1,0 | MERGE/CPTEC (ou Open-Meteo, o maior dos dois) |
| `rain_1h` — chuva na última hora | 20% | 0mm→0, 25mm→0,5, 50mm→1,0 | Open-Meteo (camada 1) / WeatherAPI.com (camada 2) |
| `rain_72h` — chuva acumulada em 72h | 20% | 0mm→0, 50mm→0,5, 100mm→1,0 | MERGE/CPTEC (ou Open-Meteo, o maior dos dois) |
| `terrain_slope` — declividade do terreno | 15% | pré-processado (0=plano/risco maior, 1=íngreme/risco menor) | NASA SRTM |
| `hydro_proximity` — proximidade a rio/canal | 12% | pré-processado (0=longe, 1=próximo) | ANA/BHO + hidrografia local |
| `tide_level` — nível de maré | 8% | 0 a 1 (só onde há `tide_code`) | CPTEC/Marinha — **fallback neutro 0,5, fonte fora do ar** |

## Por que rain_peak_3h em vez de rain_intensity

`rain_intensity` capturava só o valor no instante exato em que o cron rodava.
Picos de chuva convectiva tropical costumam durar menos de 20 minutos — o intervalo entre execuções antigas do cron.
`rain_peak_3h` resolve isso pegando o máximo horário das últimas 3 horas: um pico que já passou ainda pesa no risco.
Implementado em 19-20/07/2026.

## Limiares

- Normal:  score < 0,30
- Atenção: score 0,30 – 0,60
- Crítico:  score > 0,60

Limiares anteriores: 0,40 / 0,70.
Motivo do ajuste: evento real de chuva em Recife (bairro Nova Descoberta, `rain_72h=56,74mm`) gerou score 0,380 — classificado como "normal" com os limiares antigos. Recalibrado após observação em produção.

## Regras de crítico automático

Independente do score, o bairro entra diretamente em crítico se:
1. `rain_1h > 50mm` — chuva extrema na última hora
2. `tide_level > 0,8` **e** `rain_3h > 20mm` **e** bairro costeiro **e** município com `tide_code` **e** dado de maré com menos de 26h de idade
3. `rain_72h > 100mm` **e** `rain_1h > 0` — solo saturado recebendo qualquer chuva nova

### Guarda de recência da regra 2

A regra de maré alta + chuva costeira só avalia se o dado de maré usado tiver **menos de 26 horas** — margem que cobre um ciclo completo de maré (~6h) mais folga. Achado do relatório de testes pré-deploy: com boa parte das cidades usando `weather_cache`/`tide_cache` frequentemente desatualizado, aplicar essa regra sobre um `tide_level` muito antigo arriscaria disparar (ou deixar de disparar) com base numa maré que já não é a de agora. Sem dado recente, a regra simplesmente não avalia — mais conservador não alertar por essa via específica do que alertar errado.

## Maré condicional

Quando `city.tide_code` é `null`, a variável de maré é excluída e seu peso de 8%
redistribuído proporcionalmente entre as outras 5 variáveis:
- `rain_peak_3h`: 25% → 27,2%
- `rain_1h`: 20% → 21,7%
- `rain_72h`: 20% → 21,7%
- `terrain_slope`: 15% → 16,3%
- `hydro_proximity`: 12% → 13,0%

Hoje isso também é o efeito prático de `tide_level` estar sempre em fallback neutro nas 110 cidades **com** `tide_code` — o valor 0,5 entra no cálculo ponderado normalmente (não é a mesma coisa que redistribuição, mas o efeito líquido é próximo: a variável de maré não reflete dado real de nenhuma cidade hoje).

## Limitações honestas

- Sem dados de bueiros ou galerias pluviais — não disponíveis publicamente em nenhuma cidade mapeada.
- `rain_peak_3h` e `rain_72h` são estimativas de modelo numérico (satélite + pluviômetro combinados via MERGE), não medições físicas por pluviômetro em cada bairro.
- Eventos convectivos muito localizados podem ser subestimados pela grade de ~10km do MERGE.
- A validação histórica (`historical_events`) existe mas não tem eventos datados por bairro suficientes para uma validação estatística robusta — os casos reais abaixo são validação qualitativa pontual, não backtesting sistemático.
- O mesmo conjunto de pesos serve tanto chuva convectiva (padrão do Nordeste) quanto chuva frontal (padrão do Sul) — ainda não há diferenciação regional no modelo.

## Validações com eventos reais

**Natal, 18-19/07/2026**: 102mm em 24h — modelo classificou corretamente como crítico.

**Natal, 21/07/2026 — validação oficial do modelo**: 17 pontos de alagamento noticiados na cidade (fonte: STTU) — **13 de 13 bairros correspondentes** já estavam em crítico no modelo, com `rain_72h` entre 127-147mm via MERGE (contra ~30mm que o Open-Meteo sozinho reportava no mesmo período — a diferença que justifica manter o MERGE como fonte prioritária de chuva acumulada/pico, ver [APIs](APIs)). Esse mesmo incidente expôs uma race condition real entre o MERGE e o cron de scores rodando fora de ordem (ver [Stack](Stack)), corrigida no mesmo dia. Esta é a validação mais forte que o modelo teve até hoje — substitui o item "validar modelo com evento real" que seguia pendente desde o diagnóstico de 19/07 (ver [Diagnóstico de Cobertura](Diagnostico-Cobertura)).

**Rio Grande do Sul, frente fria (expansão Sul/Sudeste)**: ~95% dos bairros do estado em atenção/crítico simultaneamente — padrão consistente com chuva frontal cobrindo o estado inteiro, diferente do padrão localizado/convectivo do Nordeste. Validação qualitativa de que o modelo responde de forma coerente a um regime de chuva bem diferente do que foi originalmente calibrado.

Teste sintético (19/07/2026):
- `rain_1h=40, rain_72h=80, rain_peak_3h=15, terrain_slope=0.3, hydro_proximity=0.8, tide_level=0.6`
- Score calculado: 0,743 → crítico ✅
