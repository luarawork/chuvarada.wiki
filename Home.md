# Chuvarada

Mapa de risco de alagamento em tempo real para o Brasil.
Civic tech com personalidade — confiável mas humano.

## O que é

O Chuvarada cruza dados públicos de clima, terreno, hidrografia e maré para estimar o risco de alagamento por bairro em tempo real, com atualização a cada hora.

## Cobertura atual

- **16 estados** (Nordeste completo + Sul + Sudeste) — expandido de 9 estados (só Nordeste) em 20-21/07/2026
- **4.653 municípios** (100% dos municípios IBGE desses estados)
- **24.556 bairros/distritos/subdistritos**
- **100% com score calculado**
- 110 de 292 municípios costeiros (37,7%) com dado de maré cadastrado

- Salvador (BA), Recife (PE), Natal (RN) — modelo completo (bairro real + hidrografia local)
- 162 cidades com modelo parcial (hidrografia local adicional real e integrada — ver [Cobertura](Cobertura))
- Demais 4.488 cidades — modelo mínimo: clima, terreno e hidrografia nacional (BHO/ANA), sem refinamento local

## Limitações conhecidas

- 🔴 **Maré fora do ar** — a fonte CPTEC está com a tábua vazia pra qualquer estação/mês (não é bug do parser, é o serviço degradado do lado do órgão). `tide_level` fica neutro (0,5) em todo o país até uma fonte alternativa ser viabilizada.
- 🟡 **São Paulo, Campinas e Sorocaba** usam distrito administrativo em vez de bairro — o Censo 2022 do IBGE não tem `NM_BAIRRO` pra essas cidades (confirmado também no GeoSampa, portal da própria Prefeitura de SP).
- 🟡 **Centro-Oeste e Norte** ainda sem nenhuma cobertura.

Ver [Cobertura](Cobertura) para o detalhamento completo.

## Páginas desta wiki

- [Stack](Stack) — stack técnico completo
- [Database](Database) — modelagem do banco de dados
- [APIs](APIs) — fontes de dados e integrações
- [Score Model](Score-Model) — modelo de risco
- [Cobertura](Cobertura) — mapa de cobertura, níveis de dado, o que falta
- [Diagnóstico de Cobertura](Diagnostico-Cobertura) — diagnóstico histórico do Nordeste (19/07/2026) e correções aplicadas

## Links

- Repositório: [github.com/luarawork/chuvarada](https://github.com/luarawork/chuvarada)
- Documentação completa: [RELATORIO_COMPLETO.md](https://github.com/luarawork/chuvarada/blob/main/RELATORIO_COMPLETO.md)
- `/como-funciona` — explicação do modelo em linguagem acessível (dentro do app)
