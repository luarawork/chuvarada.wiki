# Cobertura Geográfica

Estado atual da cobertura geográfica e de dados do Chuvarada — cobertura nacional completa (27 estados).

## Estado atual

| Região | Estados | Municípios | Bairros/distritos |
|---|---|---:|---:|
| Nordeste | AL, BA, CE, MA, PB, PE, PI, RN, SE | 1.794 | 7.117 |
| Sul | PR, SC, RS | 1.191 | 7.549 |
| Sudeste | SP, RJ, MG, ES | 1.668 | 9.890 |
| Centro-Oeste | GO, MT, MS, DF | 467 | 1.813 |
| Norte | AM, PA, RR, AP, AC, RO, TO | 450 | 2.114 |
| **Total** | **27 estados (Brasil inteiro)** | **5.570** | **28.483** |

**5.570 de 5.570 municípios (100%) têm score de risco calculado**, incluindo os 917 municípios de Centro-Oeste e Norte cadastrados na expansão nacional. Ver nota sobre rate-limit do Open-Meteo abaixo sobre o desafio específico de completar o 1º ciclo do cron pra essa expansão.

### Detalhamento por estado (Centro-Oeste + Norte)

| Estado | Municípios | Bairros/distritos |
|---|---:|---:|
| GO | 246 | 421 |
| MT | 141 | 897 |
| MS | 79 | 462 |
| DF | 1 | 33 |
| AM | 62 | 572 |
| PA | 144 | 616 |
| RR | 15 | 70 |
| AP | 16 | 126 |
| AC | 22 | 109 |
| RO | 52 | 464 |
| TO | 139 | 157 |

**DF**: os "bairros" são as 33 Regiões Administrativas (Taguatinga, Ceilândia, Gama, Águas Claras, Sobradinho etc.) — o Censo 2022 grava `NM_MUN` e `NM_DIST` sempre como "Brasília" pra todos os 5.418 setores do DF, mas `NM_SUBDIST` tem os 33 valores reais das RAs, resolvido automaticamente pela cadeia de fallback já existente (`NM_BAIRRO → NM_SUBDIST → NM_DIST`), sem precisar de código novo.

**Norte (limitação estrutural)**: o modelo foi projetado pra alagamento urbano por chuva intensa. Cheias sazonais dos rios amazônicos (que chegam meses depois da chuva, padrão de subida/descida do nível ao longo do ano) não são capturáveis com a arquitetura atual — refletido no `data_level='minimal'` desses 7 estados.

**SRTM em floresta densa**: a elevação medida pelo satélite inclui o topo do dossel da vegetação, não o solo — infla a declividade aparente (`terrain_slope`) em áreas de mata fechada, sobretudo no Amazonas e Pará. Limitação conhecida da fonte, documentada mas não corrigida.

## O que cada nível de dado (`data_level`) significa

Critério recalculado — a versão anterior (hardcoded pras 3 primeiras cidades da expansão inicial) não refletia mais o quanto do pipeline (`terrain_slope` via SRTM, `hydro_proximity` via BHO) já está de fato populado nacionalmente, deixando praticamente todo o país em `minimal` mesmo onde o dado real já era bom.

**`hydro_proximity` agora usa ordem de Strahler ponderada em todo o Brasil** (27 estados + DF, 28.483 bairros — ver [Score Model](Score-Model) e [ADR-008](https://github.com/luarawork/chuvarada/blob/main/docs/architecture/ADR-008-strahler-hydro-proximity.md)), não mais distância bruta a qualquer curso d'água. `data_level` é uma coluna gravada em `cities`, não recalculada automaticamente — o limiar "`hydro_proximity` médio >0,70" abaixo foi o critério usado quando o breakdown 10/870/4.690 foi gerado, com o `hydro_proximity` antigo (saturado). Como os valores mudaram bastante com o reprocessamento (saturação nacional caiu de ~99% pra 0,1%), esse breakdown pode não bater mais se o critério for rodado de novo — não recalculado aqui por estar fora do escopo desta atualização.

| Nível | Cidades | Critério |
|---|---:|---|
| `full` | 10 | Hidrografia local processada (não só BHO nacional) **e** `terrain_slope` real em >95% dos bairros **e** >80% dos bairros com nome real (`name_source='bairro'`, não distrito) |
| `partial` | 870 | `hydro_proximity` médio >0,70 **e** `terrain_slope` real em >90% dos bairros **e** >50% com nome real de bairro — **ou** cidade costeira com `tide_code` cadastrado e `terrain_slope` real em >90% |
| `minimal` | 4.690 | Resto — ainda com score calculado normalmente, só sem o refinamento acima |

`minimal` não significa "sem dado" — todo bairro em qualquer nível tem score calculado normalmente. A diferença é a precisão da hidrografia/terreno e, em alguns casos, se a unidade geográfica é um bairro urbano de verdade ou uma aproximação por distrito administrativo (ver abaixo).

### `full` — as 10 cidades

Recife (PE) e 8 municípios de Sergipe (Aracaju, Barra dos Coqueiros, Boquim, Estância, Itabaiana, Lagarto, Nossa Senhora da Glória, São Cristóvão, Tobias Barreto) — os únicos com hidrografia local processada (`process_hydro_recife.py`/`process_hydro_sergipe.py`) que também batem os limiares de terreno/nome de bairro. Salvador e Natal, que estavam em `full` no critério antigo, não têm hidrografia local processada (só BHO nacional) — caem em `partial` ou `minimal` conforme os outros critérios.

### `partial` por estado (novo critério)

| Estado | Municípios | Estado | Municípios |
|---|---:|---|---:|
| RS | 128 | PI | 26 |
| SC | 121 | PA | 25 |
| CE | 91 | MA | 23 |
| SP | 57 | RN | 22 |
| MG | 55 | PB | 19 |
| PE | 43 | RO | 18 |
| MT | 42 | AL | 17 |
| AM | 41 | MS | 17 |
| PR | 40 | ES | 17 |
| RJ | 34 | BA | 13 |
| — | — | AC | 8 |
| — | — | SE | 7 |
| — | — | AP | 3 |
| — | — | GO | 2 |
| — | — | RR | 1 |

**Nota importante sobre granularidade natural do Censo**: uma varredura por "≥80% dos bairros com nome real" (sem olhar hidrografia) encontra **384 municípios** hoje classificados como `minimal`, espalhados por quase todo o país. Isso NÃO significa processamento local dedicado — reflete que o Censo 2022 do IBGE já vem com nome de bairro real na maioria dos municípios brasileiros (a exceção documentada é justamente São Paulo/Campinas/Sorocaba, que só têm distrito). Esses 384 foram mantidos em `minimal` porque a granularidade de bairro por si só não justifica upgrade — o critério é qualidade dos dados de risco (hidrografia local, maré), não nomenclatura. Ver [Database](Database).

## Por que São Paulo, Campinas e Sorocaba têm distrito em vez de bairro

Investigado especificamente porque a diferença de granularidade entre Nordeste e Sul/Sudeste levantou a suspeita de um bug de pipeline. Não é: o Censo 2022 do IBGE simplesmente não preenche `NM_BAIRRO` pra esses 3 municípios — confirmado inspecionando o shapefile bruto do IBGE diretamente (a granularidade grossa já vem da fonte). Verificado também o GeoSampa (portal de dados abertos da própria Prefeitura de São Paulo): também só disponibiliza distrito pra consulta programática, não bairro. Decisão: manter o distrito como aproximação (`name_source='distrito'`, sinalizado na UI) em vez de misturar com uma fonte alternativa de critério/granularidade diferente (ex: OpenStreetMap).

De forma mais ampla, **~38% dos 28.483 registros nacionais são distrito ou subdistrito** (10.940 de 28.483), não bairro nomeado — o Censo 2022 só nomeia bairro pra municípios grandes o suficiente; é uma limitação estrutural da fonte em todo o país, mais visível no interior mas presente também nessas 3 cidades grandes específicas. A proporção caiu com a expansão pra Centro-Oeste/Norte porque vários dos estados novos (MT, AM, RO, RR) têm maioria de bairro real.

## Cobertura de maré

312 municípios costeiros no total, dos quais **115 têm `tide_code`** cadastrado (~37%), atendidos por estações distintas do catálogo CPTEC — ver [APIs](APIs) pra lista completa código↔cidade. Os 6 códigos novos são do litoral de PA/AP: Belém, Barcarena, Breves, Salinópolis e Curuçá (PA), e Santana (AP) — este último confirmado por pesquisa como estação rotulada "-AM" por engano no próprio catálogo do CPTEC, mas geograficamente em Santana/AP (ICOMI, mina de manganês de Serra do Navio escoada pelo porto de Santana). Municípios a mais de 80km de qualquer estação de monitoramento ficaram deliberadamente **sem** `tide_code` — um dado de baixa confiança seria pior que a ausência de dado. Centro-Oeste não tem litoral (`tide_code` sempre nulo nesses 4 estados/UF).

Independente de ter ou não `tide_code`, a variável de maré está atualmente em fallback neutro (0,5) em **todo o país** — a fonte CPTEC está fora do ar (ver [APIs](APIs)). Isso não é específico de nenhuma região.

## Rate-limit do Open-Meteo em atualização em massa

Ao tentar rodar o cron manualmente com o volume nacional completo (5.570 cidades) depois de o `weather_cache` ter expirado por completo (>24h sem o cron rodar), o Open-Meteo passou a devolver HTTP 429 pra praticamente toda célula de clima, forçando fallback em cascata pro WeatherAPI.com e tornando o ciclo extremamente lento (~900 scores em 40min, contra dezenas de milhares no mesmo intervalo em ciclos anteriores). Em operação contínua (cron horário real) a demanda deveria ficar distribuída ao longo do tempo — o pico observado é específico de um cache totalmente frio simultâneo em todo o país. Vale monitorar `cron_run_stats` nos primeiros dias de operação real. Ver `scripts/diagnostico_expansao_nacional.md` no repositório principal.

## O que falta cobrir

- **Shapefile de bairro real para São Paulo, Campinas e Sorocaba**: sem fonte pública disponível hoje; reavaliar se uma fonte oficial surgir.
- **Hidrografia local do Ceará (IPECE)**: geoportal inacessível durante toda a tentativa — nunca chegou a ser baixada.
- **Hidrografia local do Rio de Janeiro (INEA)**: tentada por 4 caminhos diferentes — portal estadual da água (sigaaguas.org.br) inacessível, portal oficial do INEA com erro de certificado SSL, FTP do IBGE só disponibiliza um arquivo único de 1-2GB com todos os temas cartográficos juntos (impraticável só para hidrografia), e o único serviço ArcGIS leve encontrado (via MPRJ) responde aos metadados mas trava em qualquer consulta de dados. Nenhuma integração feita.

**Concluído**: hidrografia local da Paraíba (AESA — `Drenagem_Principal.shp` + `_rios da PARAIBA_.shp`) integrada em `hydro_proximity` via `max()` com a BHO nacional, mesmo padrão de Recife/Sergipe — 168 de 551 bairros melhoraram (média 0,906 → 0,965). Nenhum município de PB mudou de `data_level` com isso (já estavam todos no teto de `partial`).

**Concluído**: hidrografia local de Minas Gerais (IGAM/IDE-Sisema, 89.911 trechos via WFS) integrada com o mesmo princípio — ganho pequeno (46 de 3.872 bairros, média 0,9885 → 0,9886) porque o BHO nacional já cobre MG muito bem, aplicado mesmo assim por ser estritamente não regressivo. Nenhum município mudou de `data_level`.

Ver [Roadmap](Roadmap) pra lista completa e priorizada do que falta no projeto como um todo, não só cobertura geográfica.

Ver [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/docs/RELATORIO_COMPLETO.md) para o histórico completo de decisões e dificuldades por trás de cada um desses números.
