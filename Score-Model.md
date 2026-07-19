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

## Validação histórica

`historical_events` armazena eventos reais datados pra comparar contra o que
o modelo teria calculado no período. Como as fontes originalmente previstas
não tinham data por bairro, buscamos alternativas:

### Tentativas

- **S2ID (Sistema Integrado de Informações sobre Desastres) e dados abertos
  da Prefeitura do Recife**: sem data por evento associável a bairro
  específico — só contagem agregada, não utilizável pra validação temporal.
- **Cemaden — histórico de alertas emitidos** (`cemaden.gov.br/alertas-emitidos`):
  a página redireciona (HTTP 302) pra uma rota que não expõe os dados via
  requisição simples — provavelmente carregada via JavaScript client-side.
  Não foi possível extrair sem um navegador completo; não tentamos mais a
  fundo dado que o INMET (abaixo) já resolveu.
- **INMET/BDMEP** (`portal.inmet.gov.br/uploads/dadoshistoricos/{ano}.zip`):
  funcionou. Cada ZIP anual traz um CSV por estação automática do Brasil
  inteiro; localizamos as estações de Salvador (A401), Recife (A301) e
  Natal (A304) e somamos a precipitação horária por dia.

### Resultado

Baixamos 2021–2025 (os 5 anos completos mais recentes) e marcamos como
candidato a evento de alagamento todo dia com mais de 50mm acumulados em
24h — limiar consistente com a regra de "solo saturado" do próprio modelo.

| Cidade | Anos disponíveis | Dias processados | Eventos (>50mm/24h) |
|---|---|---|---|
| Salvador | 2021–2025 | 1.826 | 33 |
| Recife | 2021–2023 | 1.095 | 8 |
| Natal | 2021–2025 | 1.826 | 14 |

**Recife só tem 3 dos 5 anos**: a estação automática A301 não aparece mais
nos arquivos do INMET a partir de 2024 (não encontramos nenhuma outra
estação cadastrada como "Recife" nesse período) — provável desativação, não
investigamos a causa exata.

55 eventos no total, importados em `historical_events` com
`event_type='precipitacao_extrema'`, `source='inmet'`, `neighborhood_id=null`
(granularidade de cidade — o INMET não tem estação por bairro) e o volume de
chuva do dia em `raw_data`. Scripts: `scripts/process_inmet_extremes.py`
(gera o JSON a partir dos CSVs) e `scripts/import_inmet_events.js` (importa
pro Supabase).

Ainda não comparamos score-por-score contra esses eventos (precisaria
recalcular o clima histórico pro dia exato, e o Open-Meteo/OWM não guardam
esse detalhe por bairro retroativamente) — por ora serve como um conjunto
de datas reais conhecidas de chuva extrema pra sanity-check manual.
