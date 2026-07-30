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
| Com score calculado | 5.570 de 5.570 (100%) |
| Atualização | A cada hora |
| Municípios com `data_level` full | 10 (Recife + 8 municípios de Sergipe, incluindo Aracaju) |
| Municípios com `data_level` partial | 870 |
| Municípios com `data_level` minimal | 4.690 |

Ver [Cobertura](Cobertura) para o detalhamento por estado e por nível de dado.

## Além do mapa

Previsão de risco pros próximos 7 dias por bairro, favoritos, relatos da comunidade (pin de alagamento no mapa, com confirmação/negação de outros usuários), sugestões, comparação relatos-vs-modelo, PWA instalável — ver [Features](Features) pra lista completa. Pra como as peças se encaixam por trás (fluxo de dados, cron, rate limiting), ver [Architecture](Architecture).

A atualização a cada hora é 100% automatizada por 5 GitHub Actions (MERGE + score, clima, arquivamento pro Backblaze B2, monitoramento de tamanho do banco, regeneração diária do cache de bairros no B2) — nenhuma etapa do ciclo normal depende de alguém rodar algo manualmente. Ver [Architecture](Architecture) pro fluxo completo.

## O que ainda falta

Ampliar a cobertura de testes automatizados (39 testes hoje, cobrindo modelo de risco/relatos/alinhamento/previsão/salvaguarda de MERGE estagnado — endpoints de API, componentes React e o fluxo do cron ainda dependem de verificação manual, ver [Testing](Testing)) e calibração regional dos pesos do modelo (a estrutura já existe, os valores ainda não foram ajustados por região) são os itens mais relevantes em aberto — ver [Roadmap](Roadmap) pra lista completa e priorizada.

## Limitações conhecidas

- **Maré**: CPTEC fora do ar — fallback neutro (0,5) em todo o país, independente de o município ter `tide_code` cadastrado ou não.
- **São Paulo, Campinas e Sorocaba**: usam distrito em vez de bairro — o Censo 2022 do IBGE não preenche `NM_BAIRRO` pra esses 3 municípios (confirmado também no GeoSampa, portal da própria Prefeitura de SP).
- **Eventos convectivos sub-grade** podem ser subestimados pelo MERGE (grade de ~10km) — validado que captura bem eventos como o de Natal, mas é uma limitação teórica que permanece.
- **Amazônia (AM, PA, RR, AP, AC, RO, parte de MT)**: o modelo foi projetado para alagamento urbano por chuva intensa; cheias sazonais dos rios amazônicos (que chegam meses depois da chuva, padrão de subida/descida do nível ao longo do ano) não são capturáveis com a arquitetura atual — `data_level='minimal'` nesses estados reflete essa limitação, não falta de bairros mapeados.
- **SRTM em floresta densa**: a elevação medida pelo satélite inclui o topo do dossel da vegetação, não o solo — infla a declividade aparente em áreas de mata fechada (Norte principalmente).
- **Rate-limit do Open-Meteo em atualização em massa**: quando o cache de clima expira por completo pro país inteiro de uma vez (ex: após um período longo sem o cron rodar), o pico de demanda simultânea excede o limite do plano gratuito, tornando o ciclo bem mais lento que o normal até estabilizar — ver `docs/diagnostico_expansao_nacional.md` no repositório principal. É por isso que o clima roda num cron separado do score (ver [Architecture](Architecture)).

## Para colaboradores

- [Como contribuir](https://github.com/luarawork/chuvarada/blob/main/CONTRIBUTING.md) — setup local, testes, política de ADR/regressão
- [Changelog](https://github.com/luarawork/chuvarada/blob/main/CHANGELOG.md) — histórico de mudanças significativas

## Wiki

- [Features](Features) — o que o app faz, feature por feature
- [Architecture](Architecture) — como as peças se encaixam (fluxo de dados, cron, camadas de fallback)
- [Stack](Stack) — tecnologias e decisões técnicas
- [Database](Database) — schema, migrações, RLS
- [APIs](APIs) — endpoints da aplicação + integrações externas
- [Score Model](Score-Model) — variáveis, pesos, regras de crítico automático
- [Cobertura](Cobertura) — cobertura geográfica e de dados, por estado
- [Security](Security) — modelo de segurança atual (RLS, rate limiting, autenticação de cron)
- [Testing](Testing) — suíte automatizada (39 testes) e práticas de verificação manual
- [Roadmap](Roadmap) — o que falta, por prioridade
- [Fontes e Referências](Fontes-e-Referencias) — fontes usadas no modelo, validações contra eventos reais, contexto climático

## Links

- App em produção: [chuvarada.vercel.app](https://chuvarada.vercel.app)
- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação completa: [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/docs/RELATORIO_COMPLETO.md)
