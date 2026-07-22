# Chuvarada

Mapa de risco de alagamento em tempo real para o Brasil.
Civic tech com personalidade — confiável mas humano.

## O que é

O Chuvarada cruza dados públicos de clima, terreno, hidrografia e maré para estimar o risco de alagamento por bairro em tempo real, com atualização a cada hora. Sem jargão técnico na interface. Feito para o cidadão comum, não para especialistas.

## Cobertura atual

| Métrica | Valor |
|---|---|
| Regiões | Nordeste + Sul + Sudeste |
| Estados | 16 |
| Municípios | 4.653 |
| Bairros/distritos | 24.556 |
| Com score calculado | 100% |
| Atualização | A cada hora |
| Municípios com `data_level` full | 3 (Salvador, Recife, Natal) |
| Municípios com `data_level` partial | 162 |
| Municípios com `data_level` minimal | 4.488 |

Ver [Cobertura](Cobertura) para o detalhamento por estado e por nível de dado.

## Pendente de cobertura

- **Centro-Oeste** (GO, MT, MS, DF) — próxima expansão, sem data definida.
- **Norte** (AM, PA, RR, AP, AC, RO, TO) — próxima expansão, sem data definida. O modelo atual foi projetado para alagamento urbano por chuva intensa; cheias sazonais dos rios amazônicos (que chegam meses depois da chuva) não são capturáveis com a arquitetura atual — isso precisará ser documentado com clareza ao expandir pra lá.

## Limitações conhecidas

- **Maré**: CPTEC fora do ar desde jul/2026 — fallback neutro (0,5) em todo o país, independente de o município ter `tide_code` cadastrado ou não.
- **São Paulo, Campinas e Sorocaba**: usam distrito em vez de bairro — o Censo 2022 do IBGE não preenche `NM_BAIRRO` pra esses 3 municípios (confirmado também no GeoSampa, portal da própria Prefeitura de SP).
- **Eventos convectivos sub-grade** podem ser subestimados pelo MERGE (grade de ~10km) — validado que captura bem eventos como o de Natal, mas é uma limitação teórica que permanece.

## Links

- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação completa: [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md)
