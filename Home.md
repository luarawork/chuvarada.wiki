# Chuvarada

Mapa de risco de alagamento em tempo real para o Brasil.
Civic tech com personalidade — confiável mas humano.

## O que é

O Chuvarada cruza dados públicos de clima, terreno, hidrografia e maré para estimar o risco de alagamento por bairro em tempo real, com atualização a cada hora. Sem jargão técnico na interface. Feito para o cidadão comum, não para especialistas.

## Cobertura atual

| Métrica | Valor |
|---|---|
| Regiões | Brasil inteiro |
| Estados | 27 |
| Municípios | 5.570 |
| Bairros/distritos | 28.483 |
| Com score calculado | 4.653 de 5.570 (83,5%) — Centro-Oeste e Norte aguardam o 1º ciclo completo do cron |
| Atualização | A cada hora |
| Municípios com `data_level` full | 3 (Salvador, Recife, Natal) |
| Municípios com `data_level` partial | 167 |
| Municípios com `data_level` minimal | 5.400 |

Ver [Cobertura](Cobertura) para o detalhamento por estado e por nível de dado.

## Limitações conhecidas

- **Maré**: CPTEC fora do ar desde jul/2026 — fallback neutro (0,5) em todo o país, independente de o município ter `tide_code` cadastrado ou não.
- **São Paulo, Campinas e Sorocaba**: usam distrito em vez de bairro — o Censo 2022 do IBGE não preenche `NM_BAIRRO` pra esses 3 municípios (confirmado também no GeoSampa, portal da própria Prefeitura de SP).
- **Eventos convectivos sub-grade** podem ser subestimados pelo MERGE (grade de ~10km) — validado que captura bem eventos como o de Natal, mas é uma limitação teórica que permanece.
- **Amazônia (AM, PA, RR, AP, AC, RO, parte de MT)**: o modelo foi projetado para alagamento urbano por chuva intensa; cheias sazonais dos rios amazônicos (que chegam meses depois da chuva, padrão de subida/descida do nível ao longo do ano) não são capturáveis com a arquitetura atual — `data_level='minimal'` nesses estados reflete essa limitação, não falta de bairros mapeados.
- **SRTM em floresta densa**: a elevação medida pelo satélite inclui o topo do dossel da vegetação, não o solo — infla a declividade aparente em áreas de mata fechada (Norte principalmente).
- **Rate-limit do Open-Meteo em atualização em massa**: quando o cache de clima expira por completo pro país inteiro de uma vez (ex: após um período longo sem o cron rodar), o pico de demanda simultânea excede o limite do plano gratuito, tornando o ciclo bem mais lento que o normal até estabilizar — ver `scripts/diagnostico_expansao_nacional.md` no repositório principal.

## Links

- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação completa: [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md)
