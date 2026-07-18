# Modelo de Risco

## Variáveis e pesos

| Variável | Peso | Normalização |
|---|---|---|
| Intensidade da chuva | 25% | 0mm/h=0, 10mm/h=0.5, 30mm/h=1.0 |
| Chuva última hora | 20% | 0mm=0, 25mm=0.5, 50mm=1.0 |
| Chuva 72h | 20% | 0mm=0, 50mm=0.5, 100mm=1.0 |
| Terreno (declividade) | 15% | pré-processado (0 = plano/maior risco, 1 = íngreme) |
| Proximidade hídrica | 12% | pré-processado (0 = longe, 1 = muito próximo) |
| Maré | 8% | normalizado pelo `cptec.ts` (0–1 dentro do range do mês) |

## Fórmula

`score = Σ (variável_normalizada × peso)`, resultando em um valor entre 0.0 e 1.0.
Implementado em `lib/score.ts`.

## Níveis de risco

- 🟢 **Normal**: 0.0 – 0.4
- 🟡 **Atenção**: 0.4 – 0.7
- 🔴 **Crítico**: 0.7 – 1.0

## Regras de crítico automático

Sobrepõem o score calculado — se qualquer uma for verdadeira, o nível vira
`critical` independente do valor numérico:

1. **Chuva extrema na última hora**: `rain_1h > 50mm`.
2. **Maré alta com chuva em zona costeira**: `tide_level > 0.8 AND rain_3h > 20mm AND is_coastal`.
3. **Solo saturado com nova precipitação**: `rain_72h > 100mm AND rain_1h > 0`.

Cada regra grava o motivo em `auto_critical_reason`, exibido como banner de
alerta no painel de detalhes do bairro.

## Limitações

- Não há dados públicos de bueiros/galerias pluviais em nenhuma capital
  mapeada — a hidrografia natural e a declividade do terreno servem como
  aproximação da capacidade de escoamento urbano.
- Fidelidade do modelo varia por cidade: Salvador/Recife/Natal têm o modelo
  completo; Fortaleza/Maceió/Aracaju/João Pessoa usam hidrografia regional
  (sem dado municipal); São Luís/Teresina usam apenas clima e terreno.
- O modelo é deliberadamente conservador: prefere alertar quando o risco real
  pode ser menor a ficar em silêncio quando o risco é real.

## Validação

A validar contra eventos históricos de alagamento reportados pela Defesa
Civil/imprensa nas cidades de cobertura completa, assim que houver histórico
suficiente acumulado em `risk_events`.
