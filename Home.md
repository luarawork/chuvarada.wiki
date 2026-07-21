# Chuvarada

Mapa de risco de alagamento em tempo real para o Brasil.
Civic tech com personalidade — confiável mas humano.

## O que é

O Chuvarada cruza dados públicos de clima, terreno, hidrografia e maré para estimar o risco de alagamento por bairro em tempo real, com atualização a cada hora.

## Cobertura atual

- 16 estados (Nordeste + Sul + Sudeste) — expandido de 9 estados (só Nordeste) em 21/07/2026
- 4.653 municípios (100% dos municípios IBGE desses estados)
- 24.556 bairros/distritos
- 100% com score calculado
- 96 de 292 municípios costeiros com dado de maré

- Salvador (BA), Recife (PE), Natal (RN) — modelo completo (bairro real + hidrografia local)
- Demais capitais do Nordeste — modelo parcial ou dado mínimo, conforme disponibilidade de shapefile municipal
- PR, SC, RS, SP, RJ, MG, ES — setores censitários do IBGE (Censo 2022), SRTM e hidrografia nacional (BHO/ANA)

## Páginas desta wiki

- [Stack](Stack) — stack técnico completo
- [Database](Database) — modelagem do banco de dados
- [APIs](APIs) — fontes de dados e integrações
- [Score Model](Score-Model) — modelo de risco
- [Diagnóstico de Cobertura](Diagnostico-Cobertura) — lacunas conhecidas e correções aplicadas

## Links

- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação completa: RELATORIO_COMPLETO.md
- Documentação final: Notion (ao término do projeto)
