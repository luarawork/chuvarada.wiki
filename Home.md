# Chuvarada

Mapa de risco de alagamento em tempo real para o Brasil.
Civic tech com personalidade — confiável mas humano.

## O que é

O Chuvarada cruza dados públicos de clima, altimetria e hidrografia para estimar
o risco de alagamento por bairro em tempo real, com atualização a cada hora.

## Cobertura atual

16 estados (Nordeste + Sul + Sudeste), 4.653 municípios, 24.556 bairros/distritos
com score calculado (100%) — expandido de 9 estados (só Nordeste) em 21/07/2026.

- Salvador (BA), Recife (PE), Natal (RN) — modelo completo (bairro real + hidrografia local)
- Demais capitais do Nordeste — modelo parcial ou dado mínimo, conforme disponibilidade de shapefile municipal
- PR, SC, RS, SP, RJ, MG, ES — setores censitários do IBGE (Censo 2022), SRTM e hidrografia nacional (BHO/ANA)

## Páginas desta wiki

- [Stack](Stack) — stack técnico completo
- [Database](Database) — modelagem do banco de dados
- [APIs](APIs) — fontes de dados e integrações
- [Score Model](Score-Model) — modelo de risco

## Links úteis

- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação final: Notion (ao término do projeto)
