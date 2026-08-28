# Modelo de Risco

## Variáveis e pesos atuais

7 variáveis desde agosto/2026 (era 6) — `soil_moisture` adicionada, pesos redistribuídos pra abrir espaço (ver seção própria abaixo):

| Variável | Peso | Fonte | Normalização |
|---|---:|---|---|
| `rain_peak_3h` — pico de chuva nas últimas 3h | 22% | MERGE/CPTEC (ou Open-Meteo, o maior dos dois) | 0mm/h→0, 10mm/h→0,5, 30mm/h→1,0 |
| `rain_1h` — chuva na última hora | 15% | Open-Meteo (camada 1) / WeatherAPI.com (camada 2) | 0mm→0, 25mm→0,5, 50mm→1,0 |
| `rain_72h` — chuva acumulada em 72h | 16% | MERGE/CPTEC (ou Open-Meteo, o maior dos dois) | 0mm→0, 50mm→0,5, 100mm→1,0 |
| `terrain_slope` — declividade do terreno | 14% | NASA SRTM | pré-processado (0=plano/risco maior, 1=íngreme/risco menor) |
| `soil_moisture` — umidade do solo | 14% | Open-Meteo (índice ponderado de 4 profundidades) | 0 a 1, já normalizado na origem |
| `hydro_proximity` — proximidade a rio/canal | 11% | ANA/BHO + hidrografia local | pré-processado (0=longe, 1=próximo) |
| `tide_level` — nível de maré | 8% | CPTEC/Marinha — **fallback neutro 0,5, fonte fora do ar** | 0 a 1 (só onde há `tide_code`) |

A normalização usa `normalizeLinear(valor, meio, máximo)` — interpolação linear em dois trechos usando o ponto médio como referência de 0,5, não uma reta única até o máximo. Dá mais sensibilidade na faixa "moderada" da variável. `soil_moisture` é exceção: já vem normalizada 0-1 na origem (ver seção própria), não passa por `normalizeLinear`.

## soil_moisture — umidade do solo

Adicionada em 19/08/2026 como 7ª variável — o mesmo evento de chuva pode gerar enchente severa ou ser absorvido sem problema dependendo de quanta água o solo já retém (pilar da metodologia Flash Flood Guidance, NWS/NOAA — ver `docs/studies/variaveis-hidrologicas.md`).

`lib/weather.ts` busca 4 profundidades via Open-Meteo hourly (`soil_moisture_0_to_7cm`, `_7_to_28cm`, `_28_to_100cm`, `_100_to_255cm`) e calcula um índice ponderado pra hora mais recente:

```
índice = 0,0-7cm × 0,40 + 7-28cm × 0,30 + 28-100cm × 0,20 + 100-255cm × 0,10
```

Pesos maiores nas camadas mais rasas — mais diretamente ligadas ao escoamento superficial imediato; camadas profundas contam menos, mas ainda influenciam a capacidade de absorção ao longo de uma chuva prolongada. Open-Meteo retorna em m³/m³ (0,0 a ~0,8 dependendo do solo); normalizado dividindo por 0,5 (teto razoável) e limitado a 1.

Persistida em `weather_cache.soil_moisture` e `risk_scores.soil_moisture` (migração 044) — a segunda é necessária pro `RiskFactors.tsx` (painel de bairro) mostrar o fator, já que o componente lê `RiskScore` (colunas de `risk_scores`), não o `weather_cache` ao vivo.

**Camada 2 (WeatherAPI.com) e fallback neutro usam 0,5** — nenhuma das duas fornece umidade do solo.

## Pesos regionais

`lib/scoreConfig.ts` mapeia cada estado pra uma de 5 regiões (`nordeste`, `sul`, `sudeste`, `centro-oeste`, `norte`, via `REGION_BY_STATE`) e associa um conjunto de pesos por região (`SCORE_WEIGHTS_BY_REGION`). `calculateScore()` recebe o estado do bairro e busca o peso da região correspondente — a tabela acima já é o valor efetivo pra todas as 5 regiões hoje, porque os pesos ainda **são idênticos entre elas**. A estrutura existe pra permitir calibração diferenciada (ex: `rain_72h` com peso maior no Sul, onde a chuva frontal tende a acumular mais do que a convectiva do Nordeste) sem precisar mexer no motor de cálculo quando isso for decidido — só ajustar os valores em `SCORE_WEIGHTS_BY_REGION`. Calibrar os pesos de verdade por região exige um meteorologista/hidrólogo revisando o comportamento de cada regime de chuva, não é algo decidido só olhando o código (ver [Roadmap](Roadmap)).

## Por que rain_peak_3h em vez de rain_intensity

`rain_intensity` capturava só o valor no instante exato em que o cron rodava. Picos de chuva convectiva tropical costumam durar menos de 20 minutos — o intervalo entre execuções antigas do cron. `rain_peak_3h` resolve isso pegando o máximo horário das últimas 3 horas: um pico que já passou ainda pesa no risco. Implementado depois de observar esse padrão em produção.

## Escala e limiares

O score é calculado internamente em 0–1 (soma ponderada das variáveis abaixo) e reescalado para **1–10** para exibição — migração `042_score_scale_update.sql`, agosto/2026. A reescala trocou 3 níveis por **5**, dando mais granularidade entre "tudo bem" e "crítico":

| Nível | Score | Cor |
|---|---|---|
| Normal | < 3,0 | `#2a9d72` (verde) |
| Atenção | 3,0 – 5,0 | `#ffe066` (amarelo pastel) |
| Moderado | 5,0 – 6,5 | `#d95f02` (laranja terra) |
| Alto | 6,5 – 8,0 | `#d64045` (vermelho) |
| Crítico | ≥ 8,0 | `#7b2d8b` (roxo) |

`lib/constants.ts` (`SCORE_THRESHOLDS`/`RISK_COLORS`) é a fonte única desses valores — mapa, gráfico de histórico, legenda e alerta leem daqui, não soltam número/hex literal no JSX.

Histórico de recalibração do limiar de crítico (quando o modelo ainda era 0–1/3 níveis): 0,40 → 0,70 inicial, depois 0,30/0,60 depois de um evento real de chuva em Recife (bairro Nova Descoberta, `rain_72h=56,74mm`, score 0,380) ter sido classificado como "normal" com o limiar de 0,40. A reescala pra 1–10/5 níveis (acima) manteve a mesma posição relativa dos limiares antigos — `0,30`→`3,0`, `0,60`→`6,0` split em Moderado (6,5) e Alto (6,5-8,0) — só adicionando granularidade entre "atenção" e "crítico", faixa que antes cobria 0,30 inteiro sem discriminar risco moderado de risco alto.

## Desvio da média histórica (climatologia)

`lib/climatology.ts` (`GET /api/climatology`) calcula o desvio da `rain_72h` atual contra a média histórica do mesmo período do ano em anos anteriores, pro mesmo bairro — contextualiza um número absoluto ("87mm nas últimas 72h") com "isso é X% acima/abaixo do normal pra essa época aqui". Exibido em `components/panel/RiskFactors.tsx`, no painel de detalhe do bairro. Não entra no cálculo do score — é só contexto visual pro usuário, não uma variável ponderada.

## Regras de crítico automático

Independente do score, o bairro entra diretamente em crítico se:

1. `rain_1h > 50mm` — chuva extrema na última hora.
2. `tide_level > 0,8` **e** `rain_3h > 20mm` **e** bairro costeiro **e** município com `tide_code` **e** dado de maré com menos de 26h de idade.

**Regra 3 removida (19/08/2026)**: existia uma terceira regra (`rain_72h > 100mm` **e** `rain_1h > 1mm`, disparando crítico como proxy binário de "solo saturado recebendo chuva nova"). Com `soil_moisture` entrando como variável real e ponderada no score (ver acima), esse proxy binário ficou redundante e mais grosseiro que o sinal contínuo que passou a substituí-lo — solo saturado agora empurra o score de forma proporcional à saturação real, em vez de um corte abrupto em dois limiares de mm.

### Guarda de recência da regra 2

A regra de maré alta + chuva costeira só avalia se o dado de maré usado tiver **menos de 26 horas** — margem que cobre um ciclo completo de maré (~6h) mais folga. Achado do relatório de testes pré-deploy: com boa parte das cidades usando `weather_cache`/`tide_cache` frequentemente desatualizado, aplicar essa regra sobre um `tide_level` muito antigo arriscaria disparar (ou deixar de disparar) com base numa maré que já não é a de agora. Sem dado recente, a regra simplesmente não avalia — mais conservador não alertar por essa via específica do que alertar errado. Na prática, com o CPTEC fora do ar, essa regra nunca dispara hoje (nenhuma cidade tem dado de maré real com menos de 26h).

## Maré condicional

Quando `city.tide_code` é `null`, a variável de maré é excluída e seu peso de 8% redistribuído proporcionalmente entre as outras 6 variáveis:
- `rain_peak_3h`: 22% → 23,9%
- `rain_1h`: 15% → 16,3%
- `rain_72h`: 16% → 17,4%
- `terrain_slope`: 14% → 15,2%
- `soil_moisture`: 14% → 15,2%
- `hydro_proximity`: 11% → 12,0%

Hoje isso também é o efeito prático de `tide_level` estar sempre em fallback neutro nas 108 cidades **com** `tide_code` — o valor 0,5 entra no cálculo ponderado normalmente (não é a mesma coisa que redistribuição, mas o efeito líquido é próximo: a variável de maré não reflete dado real de nenhuma cidade hoje).

## Fonte de precipitação: MERGE vs Open-Meteo

`getBestRainData()` decide qual fonte usar pra `rain_72h`/`rain_peak_3h`:
1. Se o MERGE está indisponível ou desatualizado (>6h por `fetched_at`), usa Open-Meteo.
2. Se o MERGE está "fresco" por `fetched_at` mas travado (mesmo `rain_72h`/`rain_peak_3h` há >24h, ver salvaguarda abaixo), usa Open-Meteo sozinho (`rain_source: openmeteo_merge_stale`).
3. Caso contrário, usa o **maior valor** entre MERGE e Open-Meteo — não é "MERGE sempre vence": um evento convectivo muito localizado pode não ser bem capturado pela grade de ~10km do MERGE, e nesse caso o valor pontual da Open-Meteo pode estar mais próximo do real.

### Salvaguarda: MERGE estagnado (`last_changed_at`, migração 037)

Caso real em Naviraí/Itaquiraí (MS): `rain_72h` ficou travado em ~120mm por 45+ horas depois que a chuva real (~101mm em poucos dias) já tinha passado, mantendo os dois municípios em crítico bem depois do evento acabar.

A causa: o UPSERT de `fetch_merge_cptec.py` já atualiza `fetched_at` sempre que qualquer coluna monitorada muda — inclusive `is_near_neighborhood`, que pode alternar sem a chuva mudar nada. Isso significa que uma célula pode "parecer" fresca pelo teto de 6h mesmo com `rain_72h`/`rain_peak_3h` congelados há dias; o teto de staleness sozinho nunca detectava esse caso.

A correção adiciona `merge_cache.last_changed_at`, uma coluna separada que só avança quando `rain_72h` OU `rain_peak_3h` muda de verdade (não quando só `is_near_neighborhood` muda). `getBestRainData()` agora checa as duas coisas: `fetched_at` continua cobrindo "o cron parou de rodar"; `last_changed_at` cobre "o cron está rodando, mas o valor não sai do lugar". Célula com `last_changed_at` há mais de 24h é tratada como não confiável e o Open-Meteo passa a ser usado sozinho, em vez de entrar no `max()` — que só reforçaria o valor travado.

`app/api/cron/scores/route.ts` (Cron A) loga quantas células ficaram estagnadas em cada rodada e devolve esse número no campo `stagnant_merge_cells` da resposta do endpoint.

## Reprocessamento de hydro_proximity com ordem de Strahler

`hydro_proximity` era calculado tratando todo curso d'água da BHO/ANA com o mesmo peso (`unary_union` de toda a hidrografia, `scripts/python/process_bho.py`) — resultado: a variável ficava saturada perto de 1,0 pra 99% dos bairros do país, sem discriminar bairro perto de um rio de verdade de bairro perto só de um córrego urbano qualquer. Isso impedia inclusive distinguir mecanismo de inundação fluvial de alagamento urbano (ver [Roadmap](Roadmap)).

A BHO/ANA (`geoft_bho_curso_dagua.gpkg`) tem duas colunas não usadas antes: `nuordemcda` (ordem hierárquica do trecho) e `nuareabacc` (área de bacia contribuinte, km²). Novo script `scripts/python/process_bho_strahler.py` usa as duas pra ponderar: pra cada bairro, `score = max(peso_da_ordem × (1 − distância_normalizada))` entre todos os trechos de rio num raio de 0,2° (~22km) — o bairro herda o score do melhor trecho no raio, não só do mais próximo.

**Achado importante**: `nuordemcda` está na direção OPOSTA da convenção clássica de Strahler. Nos dados reais (2.751.685 trechos nacionais), ordem 1 = tronco principal de maior porte (mediana de 4,3km² de área de bacia, com trechos individuais chegando a 5,9 milhões de km²), e a área de bacia cai monotonicamente até ordem 13 (mediana de 0,048km², cabeceira mínima) — confirmado comparando `nuareabacc` por ordem no dataset inteiro. A documentação pública da ANA nomeia o conceito equivalente como `CDA_NU_ORDEM`, mas não deixa essa inversão óbvia — só ficou clara inspecionando os dados reais.

### Pesos por ordem (direção corrigida — ordem 1 = maior porte)

| Ordem | Peso | % dos trechos nacionais |
|---|---|---|
| 1 | 1,00 | 0,11% |
| 2 | 0,90 | 1,59% |
| 3 | 0,75 | 7,79% |
| 4 | 0,60 | 18,12% |
| 5 | 0,45 | 24,84% |
| 6 | 0,35 | 22,85% |
| 7 | 0,25 | 15,11% |
| 8 | 0,15 | 6,96% |
| 9 | 0,10 | 2,16% |
| ≥10 | 0,08 | 0,46% |
| nulo | 0,30 (neutro) | — |

Degradê suave em vez de degraus abruptos (66% dos trechos nacionais caem entre ordem 4 e 6) — **sem validação de hidrólogo**, mesma ressalva da calibração regional acima.

### Impacto medido

Simulado primeiro em RN e RS (3.971 bairros), depois aplicado nos outros 25 estados + DF (24.512 bairros) — 28.483 no total, cobertura nacional completa.

| Escopo | Bairros | Saturados (≥0,999) antes → depois |
|---|---|---|
| RN | 375 | 60,0% → 0,3% |
| RS | 3.596 | 81,9% → 0,2% |
| Brasil (27 estados + DF) | 28.483 | ~99% → 0,1% (36 bairros) |

Casos de validação continuam fazendo sentido com os novos valores: em Natal, os bairros do evento real de alagamento (Candelária 0,77, Cidade da Esperança 0,80, Capim Macio 0,74, Ponta Negra 0,74, Potengi 0,89) saem da saturação mas seguem altos — condizente com o estuário do Potengi, um rio de porte real. Em Santa Maria, os bairros da evacuação real do Vacacaí-Mirim (Camobi 0,69, Km Três 0,74, Campestre do Menino Deus 0,74) ficam numa faixa moderado-alta — nem zerados, nem no teto artificial de antes. Nacionalmente, os bairros mais próximos de rio nas 5 capitais de referência também fazem sentido: Porto Alegre 0,999, Salvador 0,996, Recife 0,994, Belém ~0,87, Manaus ~0,87.

**Status**: aplicado nacionalmente (28.483 bairros, 27 estados + DF) — ver [ADR-008](https://github.com/luarawork/chuvarada/blob/main/docs/architecture/ADR-008-strahler-hydro-proximity.md).

### Investigação do raio de busca fixo (0,2°, ~22km)

Belém e Manaus terem ficado um pouco mais baixas que as outras 3 capitais de referência (~0,87 vs ≥0,99) levantou a suspeita de que o raio de 22km pudesse estar cortando os rios de grande porte da Amazônia, subestimando `hydro_proximity` especificamente ali. Investigado com dados reais (distribuição nacional por estado, zeros, comparação direta entre 12 capitais) — **hipótese não confirmada, raio considerado adequado**:

- **Zeros nacionais**: só 2 em 28.483 bairros (0,007%) — Fernando de Noronha (arquipélago isolado, sem rio mapeado no raio, correto) e Goiabeiras/Vitória-ES (bug de centroide não relacionado ao raio, corrigido — ver [Roadmap](Roadmap)). Nenhuma concentração regional.
- **Estados com média mais baixa**: DF (0,484), PR (0,520), RR (0,568), SP (0,576) — todos sem rio de grande porte, não os estados amazônicos. AM (0,769) e PA (0,747) ficam no meio da tabela nacional.
- **Teste decisivo — 12 capitais comparadas**: Manaus (0,723) e Belém (0,748) ficam **acima** de Curitiba (0,445, a mais baixa de todas) e São Paulo (0,594). Se o raio estivesse cortando os rios amazônicos, Manaus e Belém deveriam ser as piores do grupo — em vez disso, ficam no meio, condizente com estarem de fato perto de rios de grande porte.
- **Municípios grandes (>20 bairros) com média suspeita**: a lista inteira é interior de SP/MG/PR (Mococa, Ribeirão Preto, Poços de Caldas, Varginha, Londrina) — planalto sem rio grande. Nenhum município amazônico aparece.

Conclusão: as médias baixas refletem geografia real (interior sem rio de porte), não uma limitação do raio de busca. Recomendação: manter o raio de 0,2° como está.

**Nota sobre distritos administrativos (agosto/2026):**
855 municípios têm distritos (name_source='distrito') com
centroides corrigidos para centroide ponderado pela população
(Censo 2022). Antes da correção, centroides geométricos de
polígonos enormes ficavam centenas de km da população real.
4.522 distritos tiveram hydro_proximity recalculado após
a correção de centroide. Ver [Database](Database) e
`docs/reports/investigacao_distritos_bairros.md`.

## Previsão de score pros próximos 7 dias

`lib/riskForecast.ts` roda o mesmo `calculateScore()` uma vez por dia, usando a previsão diária de chuva da Open-Meteo (`getDailyRainForecast`) em vez de dado observado — vento/umidade/pressão entram como valores neutros fixos, então só a chuva prevista muda o resultado de um dia pro outro. `tide_level` usado é `0,5` fixo se o município tem `tide_code`, senão `null` (nunca o valor real do dia, que não existe pra data futura) — por isso a regra 2 de crítico automático nunca dispara numa previsão futura. Cada dia carrega uma `confidence` que decai linearmente de 1,0 (hoje) a 0,4 (dia 7), refletindo que a incerteza meteorológica cresce com o horizonte de previsão. Consumido por `GET /api/forecast/[neighborhoodId]` (ver [APIs](APIs)) e exibido na aba "Próximos dias" do painel de bairro (ver [Features](Features)).

## Validações com eventos reais

**Natal**: 102-113,6mm em 24h confirmados (Emparn/Tribuna do Norte) — o modelo, usando o MERGE, classificou corretamente como crítico (ex.: Pitimbú, `rain_72h≈127-147mm` via MERGE contra ~30mm que a Open-Meteo sozinha reportava no mesmo período — a diferença que justifica manter o MERGE como fonte prioritária de chuva acumulada/pico).

**Natal — validação oficial do modelo**: 17 pontos de alagamento noticiados na cidade (fonte: STTU) — **13 de 13 bairros correspondentes** já estavam em crítico no modelo, com `rain_72h` na faixa de 127-147mm via MERGE. Esse mesmo incidente expôs a race condition real entre o MERGE e o cron de scores rodando fora de ordem (ver [Stack](Stack)), corrigida logo em seguida. Esta é a validação mais forte que o modelo teve até hoje.

**Rio Grande do Sul, frente fria (expansão Sul/Sudeste)**: ~95% dos bairros do estado em atenção/crítico simultaneamente — padrão consistente com chuva frontal cobrindo o estado inteiro, diferente do padrão localizado/convectivo típico do Nordeste. Validação qualitativa de que o modelo responde de forma coerente a um regime de chuva bem diferente do que foi originalmente calibrado.

Teste sintético: `rain_1h=40, rain_72h=80, rain_peak_3h=15, terrain_slope=0,3, hydro_proximity=0,8, tide_level=0,6` → score 0,743 → crítico ✅

## Lógica de alinhamento relatos vs modelo (`lib/alignmentUtils.ts`)

Usada em `/analise` pra comparar o nível calculado pelo modelo com a gravidade que a comunidade relatou pro mesmo local/período (ver [Features](Features)). Em vez de cálculo numérico (diferença entre 2 escalas deslocadas), usa mapeamento explícito por par categoria-a-categoria — cada uma das 9 combinações possíveis está escrita por extenso, mais fácil de auditar do que uma fórmula:

| Modelo | Relato | Resultado |
|---|---|---|
| Normal | Leve | ⚠️ Diverge levemente |
| Normal | Moderado | 🔴 Diverge |
| Normal | Grave | 🔴 Diverge muito |
| Atenção | Leve | 🔵 Modelo conservador |
| Atenção | Moderado | ✅ Alinha |
| Atenção | Grave | ⚠️ Diverge levemente |
| Crítico | Leve | 🔵 Possível falso alarme |
| Crítico | Moderado | 🔵 Modelo conservador |
| Crítico | Grave | ✅ Alinha |

**Correção aplicada**: a lógica anterior calculava a divergência por diferença numérica entre o nível do modelo e a gravidade do relato. Esse cálculo produzia um resultado não intuitivo pro par Crítico+Grave — o caso em que o modelo e a comunidade mais concordam — classificando-o como "Diverge levemente" em vez de "Alinha" (`diff = 3-2 = 1`, mesmo diff de outros pares que de fato divergem). O mapeamento explícito corrige isso: Crítico+Grave e Atenção+Moderado são os pares que alinham de verdade; os demais refletem o grau de divergência pretendido originalmente. Coberto por `tests/unit/alignment.test.ts` (ver [Testing](Testing)).

## Limitações honestas

### Estruturais
- Sem dados de bueiros ou galerias pluviais — não disponíveis publicamente em nenhuma cidade mapeada.
- Maré sempre em 0,5 enquanto o CPTEC estiver inativo — a regra 2 de crítico automático nunca dispara.
- `rain_peak_3h`/`rain_72h` são estimativas de modelo numérico (satélite + pluviômetro combinados via MERGE), não medição física por pluviômetro em cada bairro.
- Eventos convectivos muito localizados podem ser subestimados pela grade de ~10km do MERGE — no caso de Natal o MERGE capturou bem, mas isso não garante captura de todo evento sub-grade.
- A validação histórica (`historical_events`) existe (55 eventos importados) mas não tem granularidade por bairro suficiente pra uma validação estatística sistemática — os casos acima são validação qualitativa pontual, não backtesting em escala.
- A estrutura de pesos por região existe (`lib/scoreConfig.ts`, ver acima), mas os valores ainda são idênticos entre elas — na prática, o mesmo conjunto de pesos ainda serve tanto pra chuva convectiva (padrão do Nordeste) quanto pra chuva frontal (padrão do Sul), até a calibração de fato acontecer.
- Os pesos por ordem de Strahler do `hydro_proximity` reprocessado (ver acima) também não têm validação de hidrólogo — degradê definido por julgamento a partir da distribuição real dos dados, não calibração formal. O reprocessamento já cobre o Brasil inteiro, mas validação contra evento real só existe pra RN e RS — o resto do país foi conferido só por plausibilidade geográfica, não contra um caso de alagamento documentado.

### Por tipo de evento
- Cheias sazonais de rio (Pantanal, Amazônia): o modelo não foi projetado pra esse padrão — a cheia chega meses depois da chuva que a causou, não é capturável pela arquitetura atual.
- Alagamento por falha de infraestrutura (bueiro entupido, etc.): não capturável sem dado de infraestrutura, que não existe publicamente.

### Por cidade
- São Paulo, Campinas e Sorocaba: usam distrito em vez de bairro — o risco é calculado pro distrito inteiro, que pode cobrir área bem maior que um bairro típico.
