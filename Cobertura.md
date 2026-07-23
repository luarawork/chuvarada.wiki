# Cobertura Geográfica

Estado atual da cobertura geográfica e de dados do Chuvarada (23/07/2026) — cobertura nacional completa (27 estados).

## Estado atual

| Região | Estados | Municípios | Bairros/distritos |
|---|---|---:|---:|
| Nordeste | AL, BA, CE, MA, PB, PE, PI, RN, SE | 1.794 | 7.117 |
| Sul | PR, SC, RS | 1.191 | 7.549 |
| Sudeste | SP, RJ, MG, ES | 1.668 | 9.890 |
| Centro-Oeste | GO, MT, MS, DF | 467 | 1.813 |
| Norte | AM, PA, RR, AP, AC, RO, TO | 450 | 2.114 |
| **Total** | **27 estados (Brasil inteiro)** | **5.570** | **28.483** |

**4.653 de 5.570 municípios (83,5%) têm score de risco calculado** — os 917 municípios de Centro-Oeste e Norte foram cadastrados nesta expansão (22-23/07/2026) mas ainda aguardam o 1º ciclo completo do cron bem-sucedido. Ver nota sobre rate-limit do Open-Meteo abaixo.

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

| Nível | Cidades | O que tem |
|---|---:|---|
| `full` | 3 | Salvador (BA), Recife (PE), Natal (RN) — bairro real do IBGE + hidrografia municipal própria, combinada com a BHO nacional |
| `partial` | 167 | Hidrografia local/regional real e **integrada** (Aracaju + os 71 municípios de Sergipe com SERhidro), sem o refinamento completo das 3 `full`. Inclui 5 municípios costeiros do Norte (Macapá e Calçoene/AP, Afuá/Bragança/Soure/PA) que casaram bairro real + litoral no critério automático |
| `minimal` | 5.400 | Bairro/distrito do Censo 2022 + terreno (SRTM) + hidrografia nacional (BHO) — sem nenhum refinamento local |

`minimal` não significa "sem dado" — todo bairro em qualquer nível tem score calculado normalmente. A diferença é a precisão da hidrografia e, em alguns casos, se a unidade geográfica é um bairro urbano de verdade ou uma aproximação por distrito administrativo (ver abaixo).

### `partial` por estado

| Estado | Municípios | Exemplos |
|---|---:|---|
| SE | 75 | Aracaju + 71 municípios com SERhidro integrada + 3 outros costeiros |
| SC | 18 | Florianópolis, Itajaí, Joinville, Balneário Camboriú... |
| RS | 13 | Porto Alegre, Rio Grande, Guaíba, Viamão... |
| RJ | 11 | Rio de Janeiro, Niterói, Angra dos Reis, Macaé... |
| SP | 11 | Santos, Guarujá, São Vicente, Ubatuba... |
| CE | 7 | Fortaleza, Caucaia, Aracati, Itapipoca... |
| PE | 7 | Olinda, Jaboatão dos Guararapes, Igarassu, Cabo de Santo Agostinho, Paulista, Ipojuca, Itapissuma |
| ES | 6 | Vitória, Vila Velha, Serra, Guarapari, Linhares, Aracruz |
| BA | 3 | Ilhéus, Lauro de Freitas, Uruçuca |
| PB | 3 | João Pessoa, Cabedelo, Santa Rita |
| PI | 3 | Parnaíba, Luís Correia, Ilha Grande |
| AL | 2 | Maceió, Barra de São Miguel |
| MA | 1 | São José de Ribamar |
| PR | 1 | Paranaguá |
| RN | 1 | Parnamirim |

O critério foi revisado em 21/07/2026: o critério antigo de `partial` exigia cidade costeira **e** shapefile de bairro real ao mesmo tempo, deixando de fora todo o estado de Sergipe fora de Aracaju (que tem hidrografia SERhidro integrada via `max()` com a BHO, não só a capital). Teresina (PI) também tinha sido promovida numa primeira passada por ter 100% dos bairros com nome real — **revertido**: essa tentativa de shapefile municipal específico foi bloqueada por WAF/JS (ver [APIs](APIs)), então o nome real de Teresina vem do Censo 2022 puro, mesma categoria dos 384 municípios abaixo, não de processamento local dedicado.

**Nota importante sobre granularidade natural do Censo**: uma varredura por "≥80% dos bairros com nome real" (sem olhar hidrografia) encontra **384 municípios** hoje classificados como `minimal`, espalhados por quase todo o país. Isso NÃO significa processamento local dedicado — reflete que o Censo 2022 do IBGE já vem com nome de bairro real na maioria dos municípios brasileiros (a exceção documentada é justamente São Paulo/Campinas/Sorocaba, que só têm distrito). Esses 384 foram mantidos em `minimal` porque a granularidade de bairro por si só não justifica upgrade — o critério é qualidade dos dados de risco (hidrografia local, maré), não nomenclatura. Ver [Database](Database).

## Por que São Paulo, Campinas e Sorocaba têm distrito em vez de bairro

Investigado especificamente (diagnóstico de 20/07/2026) porque a diferença de granularidade entre Nordeste e Sul/Sudeste levantou a suspeita de um bug de pipeline. Não é: o Censo 2022 do IBGE simplesmente não preenche `NM_BAIRRO` pra esses 3 municípios — confirmado inspecionando o shapefile bruto do IBGE diretamente (a granularidade grossa já vem da fonte). Verificado também o GeoSampa (portal de dados abertos da própria Prefeitura de São Paulo): também só disponibiliza distrito pra consulta programática, não bairro. Decisão: manter o distrito como aproximação (`name_source='distrito'`, sinalizado na UI) em vez de misturar com uma fonte alternativa de critério/granularidade diferente (ex: OpenStreetMap).

De forma mais ampla, **~38% dos 28.483 registros nacionais são distrito ou subdistrito** (10.940 de 28.483), não bairro nomeado — o Censo 2022 só nomeia bairro pra municípios grandes o suficiente; é uma limitação estrutural da fonte em todo o país, mais visível no interior mas presente também nessas 3 cidades grandes específicas. A proporção caiu com a expansão pra Centro-Oeste/Norte porque vários dos estados novos (MT, AM, RO, RR) têm maioria de bairro real.

## Cobertura de maré

312 municípios costeiros no total, dos quais **115 têm `tide_code`** cadastrado (~37%), atendidos por estações distintas do catálogo CPTEC — ver [APIs](APIs) pra lista completa código↔cidade. Os 6 códigos novos são do litoral de PA/AP: Belém, Barcarena, Breves, Salinópolis e Curuçá (PA), e Santana (AP) — este último confirmado por pesquisa como estação rotulada "-AM" por engano no próprio catálogo do CPTEC, mas geograficamente em Santana/AP (ICOMI, mina de manganês de Serra do Navio escoada pelo porto de Santana). Municípios a mais de 80km de qualquer estação de monitoramento ficaram deliberadamente **sem** `tide_code` — um dado de baixa confiança seria pior que a ausência de dado. Centro-Oeste não tem litoral (`tide_code` sempre nulo nesses 4 estados/UF).

Independente de ter ou não `tide_code`, a variável de maré está atualmente em fallback neutro (0,5) em **todo o país** — a fonte CPTEC está fora do ar (ver [APIs](APIs)). Isso não é específico de nenhuma região.

## Rate-limit do Open-Meteo em atualização em massa

Ao tentar rodar o cron manualmente com o volume nacional completo (5.570 cidades) depois de o `weather_cache` ter expirado por completo (>24h sem o cron rodar), o Open-Meteo passou a devolver HTTP 429 pra praticamente toda célula de clima, forçando fallback em cascata pro WeatherAPI.com e tornando o ciclo extremamente lento (~900 scores em 40min, contra dezenas de milhares no mesmo intervalo em ciclos anteriores). Em operação contínua (cron horário real) a demanda deveria ficar distribuída ao longo do tempo — o pico observado é específico de um cache totalmente frio simultâneo em todo o país. Vale monitorar `cron_run_stats` nos primeiros dias de operação real. Ver `scripts/diagnostico_expansao_nacional.md` no repositório principal.

## O que falta cobrir e quando

- **1º ciclo de `risk_scores` para Centro-Oeste e Norte**: os 917 municípios já estão cadastrados e prontos, só falta o cron completar um ciclo sem esbarrar no rate-limit acima.
- **Shapefile de bairro real para São Paulo, Campinas e Sorocaba**: sem fonte pública disponível hoje; reavaliar se uma fonte oficial surgir.
- **Hidrografia local do Ceará (IPECE)**: geoportal inacessível durante toda a tentativa — nunca chegou a ser baixada.
- **Hidrografia local da Paraíba (AESA)**: baixada, mas o cruzamento com a BHO nacional (que já cobre 100% de PB) nunca foi concluído — fica como melhoria de precisão futura, não como correção de lacuna.

Ver [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md) para o histórico completo de decisões e dificuldades por trás de cada um desses números.
