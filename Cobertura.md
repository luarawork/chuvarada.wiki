# Cobertura

Estado atual da cobertura geográfica e de dados do Chuvarada (21/07/2026).

## Números gerais

| Métrica | Valor |
|---|---:|
| Estados cobertos | 16 |
| Municípios | 4.653 |
| Bairros/distritos/subdistritos | 24.556 |
| Com score calculado | 100% |
| Municípios costeiros | 292 |
| Municípios costeiros com `tide_code` | 110 (37,7%) |

## Mapa de cobertura por estado

**Cobertos (16):**
- Nordeste (cobertura original, desde 19/07): AL, BA, CE, MA, PB, PE, PI, RN, SE — 1.794 municípios
- Sul + Sudeste (expansão de 20-21/07): ES, MG, PR, RJ, RS, SC, SP — 2.859 municípios

**Não cobertos:**
- Centro-Oeste (DF, GO, MT, MS)
- Norte (AC, AM, AP, PA, RO, RR, TO)

Sul e Sudeste entraram antes de Centro-Oeste e Norte por concentrarem mais população urbana e mais eventos de chuva intensa documentados publicamente — não há data definida para expandir aos estados restantes.

## O que cada nível de dado (`data_level`) significa

| Nível | Cidades | O que tem |
|---|---:|---|
| `full` | 3 | Salvador (BA), Recife (PE), Natal (RN) — bairro real do IBGE + hidrografia municipal própria, combinada com a BHO nacional |
| `partial` | 162 | Hidrografia local/regional adicional real e integrada (Aracaju + os 71 municípios de Sergipe com SERhidro), sem o refinamento completo das 3 `full` |
| `minimal` | 4.488 | Bairro/distrito do Censo 2022 + terreno (SRTM) + hidrografia nacional (BHO) — sem nenhum refinamento local |

O que foi de fato integrado como hidrografia local, hoje:
- **Recife** — hidrografia municipal (Secretaria de Meio Ambiente): ✅ integrada.
- **Sergipe** — SERhidro/SEMAC (71 municípios, não só Aracaju): ✅ integrada.
- **Paraíba** — AESA: ❌ identificada e baixada, **não** integrada (nunca gerou `UPDATE` em `hydro_proximity`).
- **Ceará** — IPECE: ❌ identificada, geoportal **inacessível** durante toda a tentativa.

Revisado em 21/07/2026 (91 → 162): o critério antigo de `partial` exigia
cidade costeira **e** shapefile de bairro real ao mesmo tempo, deixando de
fora todo o estado de Sergipe fora de Aracaju (que tem hidrografia SERhidro
integrada via `max()` com a BHO, não só a capital). Teresina (PI) também
tinha sido promovida numa primeira passada por ter 100% dos bairros com
nome real — **revertido**: essa tentativa de shapefile municipal
específico foi bloqueada por WAF/JS (ver [APIs](APIs)), então o nome real
de Teresina vem do Censo 2022 puro, mesma categoria dos 384 municípios
abaixo, não de processamento local dedicado. Uma varredura à parte por
"≥80% dos bairros com nome real" (sem olhar hidrografia) encontra **384
municípios** em `minimal` espalhados pelo país — não promovidos, porque
isso reflete o Censo 2022 do IBGE já vir granular na maioria dos
municípios, não trabalho de processamento local dedicado (ver
[Database](Database) e
[RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md)
pra critério completo).

`minimal` não significa "sem dado" — todo bairro em qualquer nível tem score calculado normalmente. A diferença é a precisão da hidrografia e, em alguns casos, se a unidade geográfica é um bairro urbano de verdade ou uma aproximação por distrito administrativo (ver abaixo).

## Por que São Paulo, Campinas e Sorocaba têm distrito em vez de bairro

Investigado especificamente (diagnóstico de 20/07/2026) porque a diferença de granularidade entre Nordeste e Sul/Sudeste levantou a suspeita de um bug de pipeline. Não é: o Censo 2022 do IBGE simplesmente não preenche `NM_BAIRRO` pra esses 3 municípios — confirmado inspecionando o shapefile bruto do IBGE diretamente (a granularidade grossa já vem da fonte). Verificado também o GeoSampa (portal de dados abertos da própria Prefeitura de São Paulo): também só disponibiliza distrito pra consulta programática, não bairro. Decisão: manter o distrito como aproximação (`name_source='distrito'`, sinalizado na UI) em vez de misturar com uma fonte alternativa de critério/granularidade diferente (ex: OpenStreetMap).

De forma mais ampla, **~46% dos 24.556 registros nacionais são distrito ou subdistrito**, não bairro nomeado — o Censo 2022 só nomeia bairro pra municípios grandes o suficiente; é uma limitação estrutural da fonte em todo o país, mais visível no interior mas presente também nessas 3 cidades grandes específicas.

## Cobertura de maré

292 municípios costeiros, dos quais 110 têm `tide_code` cadastrado. Municípios a mais de 80km de qualquer estação de monitoramento ficaram deliberadamente **sem** `tide_code` — um dado de baixa confiança seria pior que a ausência de dado.

Independente de ter ou não `tide_code`, a variável de maré está atualmente em fallback neutro (0,5) em **todo o país** — a fonte CPTEC está fora do ar (ver [APIs](APIs)). Isso não é específico de nenhuma região.

## O que falta cobrir e quando

- **Centro-Oeste e Norte**: sem data definida.
- **Shapefile de bairro real para São Paulo, Campinas e Sorocaba**: sem fonte pública disponível hoje; reavaliar se uma fonte oficial surgir.
- **Hidrografia local do Ceará**: geoportal (IPECE) inacessível nesta pesquisa; pendente de nova tentativa.
- **Hidrografia local da Paraíba**: já baixada, falta integrar ao cálculo (PB já tem 100% de `hydro_proximity` via BHO, então é upgrade de precisão, não correção).

Ver [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md) para o histórico completo de decisões e dificuldades por trás de cada um desses números.
