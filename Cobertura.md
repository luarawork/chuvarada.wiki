# Cobertura Geográfica

Estado atual da cobertura geográfica e de dados do Chuvarada (21/07/2026).

## Estado atual

| Região | Estados | Municípios | Bairros/distritos |
|---|---|---:|---:|
| Nordeste | AL, BA, CE, MA, PB, PE, PI, RN, SE | 1.794 | 7.117 |
| Sul | PR, SC, RS | 1.191 | 7.549 |
| Sudeste | SP, RJ, MG, ES | 1.668 | 9.890 |
| **Total** | **16 estados** | **4.653** | **24.556** |

100% dos bairros têm score de risco calculado, atualizado a cada hora.

## Pendente

| Região | Estados | Estimativa de municípios | Previsão |
|---|---|---:|---|
| Centro-Oeste | GO, MT, MS, DF | ~450 | Próxima expansão, sem data definida |
| Norte | AM, PA, RR, AP, AC, RO, TO | ~450 | Próxima expansão, sem data definida |

Nota sobre o Norte: o modelo atual foi projetado pra alagamento urbano por chuva intensa. Cheias sazonais dos rios amazônicos (que chegam meses depois da chuva) não são capturáveis com a arquitetura atual — isso será documentado claramente ao expandir pra lá.

## O que cada nível de dado (`data_level`) significa

| Nível | Cidades | O que tem |
|---|---:|---|
| `full` | 3 | Salvador (BA), Recife (PE), Natal (RN) — bairro real do IBGE + hidrografia municipal própria, combinada com a BHO nacional |
| `partial` | 162 | Hidrografia local/regional real e **integrada** (Aracaju + os 71 municípios de Sergipe com SERhidro), sem o refinamento completo das 3 `full` |
| `minimal` | 4.488 | Bairro/distrito do Censo 2022 + terreno (SRTM) + hidrografia nacional (BHO) — sem nenhum refinamento local |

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

De forma mais ampla, **~46% dos 24.556 registros nacionais são distrito ou subdistrito**, não bairro nomeado — o Censo 2022 só nomeia bairro pra municípios grandes o suficiente; é uma limitação estrutural da fonte em todo o país, mais visível no interior mas presente também nessas 3 cidades grandes específicas.

## Cobertura de maré

292 municípios costeiros no total, dos quais **108 têm `tide_code`** cadastrado (~37%), atendidos por 38 estações distintas do catálogo CPTEC — ver [APIs](APIs) pra lista completa código↔cidade. Municípios a mais de 80km de qualquer estação de monitoramento ficaram deliberadamente **sem** `tide_code` — um dado de baixa confiança seria pior que a ausência de dado.

Independente de ter ou não `tide_code`, a variável de maré está atualmente em fallback neutro (0,5) em **todo o país** — a fonte CPTEC está fora do ar (ver [APIs](APIs)). Isso não é específico de nenhuma região.

## O que falta cobrir e quando

- **Centro-Oeste e Norte**: sem data definida.
- **Shapefile de bairro real para São Paulo, Campinas e Sorocaba**: sem fonte pública disponível hoje; reavaliar se uma fonte oficial surgir.
- **Hidrografia local do Ceará (IPECE)**: geoportal inacessível durante toda a tentativa — nunca chegou a ser baixada.
- **Hidrografia local da Paraíba (AESA)**: baixada, mas o cruzamento com a BHO nacional (que já cobre 100% de PB) nunca foi concluído — fica como melhoria de precisão futura, não como correção de lacuna.

Ver [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md) para o histórico completo de decisões e dificuldades por trás de cada um desses números.
