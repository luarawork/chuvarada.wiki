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

A atualização a cada hora é 100% automatizada por 7 GitHub Actions (MERGE + score, clima, arquivamento pro Backblaze B2, monitoramento de saúde operacional do banco, monitoramento semanal de qualidade dos dados, regeneração diária do cache de bairros no B2, atualização diária de maré via TideCheck) — nenhuma etapa do ciclo normal depende de alguém rodar algo manualmente. Ver [Architecture](Architecture) pro fluxo completo.

## O que ainda falta

Ampliar a cobertura de testes automatizados (63 testes hoje, cobrindo modelo de risco, relatos, alinhamento, previsão, regressões de UI e salvaguarda de MERGE estagnado). Endpoints de API, componentes React e fluxo E2E ainda dependem de verificação manual — testes Playwright estão planejados e os `data-testid` já estão prontos nos componentes (ver [Testing](Testing)). Calibração regional dos pesos do modelo também segue em aberto — a estrutura existe, os valores ainda não foram ajustados por região (ver [Roadmap](Roadmap)).

## Limitações conhecidas

- **Maré**: CPTEC fora do ar desde 2018, substituído pela TideCheck API (UHSLC real ou FES2022 modelo). Rollout praticamente completo: 113 das 115 cidades costeiras já com estação atribuída e cache válido (29 com estação real UHSLC, 84 via modelo FES2022); as 2 restantes ainda caem no fallback neutro (0,5) até o cron diário terminar de atribuir — ver [Roadmap](Roadmap) e [ADR-009](https://github.com/luarawork/chuvarada/blob/main/docs/architecture/ADR-009-tidecheck-integration.md).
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
- [Testing](Testing) — suíte automatizada (63 testes) e práticas de verificação manual
- [Roadmap](Roadmap) — o que falta, por prioridade
- [Fontes e Referências](Fontes-e-Referencias) — fontes usadas no modelo, validações contra eventos reais, contexto climático

## Links

- App em produção: [chuvarada.vercel.app](https://chuvarada.vercel.app)
- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação completa: [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/docs/RELATORIO_COMPLETO.md)
