# Testing

## Testes automatizados (Vitest)

O projeto usa Vitest para testes unitários e de regressão.

### Como rodar

```bash
npm test           # rodar uma vez
npm run test:watch # modo watch (re-roda ao salvar)
```

### Cobertura atual — 48 testes em 5 arquivos

| Arquivo | O que cobre |
|---|---|
| `tests/unit/score.test.ts` | Modelo de risco, limiares, regras automáticas |
| `tests/unit/reports.test.ts` | Expiração de relatos, peso por confirmação |
| `tests/unit/alignment.test.ts` | 9 pares de alinhamento relato vs modelo |
| `tests/unit/riskForecast.test.ts` | Previsão de score pros próximos 7 dias (`lib/riskForecast.ts`) — tamanho da série, acumulado de 72h, decaimento de confiança, propagação de erro |
| `tests/regression/critical-bugs.test.ts` | Regressão dos bugs críticos encontrados em produção |

Descrições de teste seguem o formato "dado/quando/então" (`tests/unit/score.test.ts` e `tests/regression/critical-bugs.test.ts`) — cada `it()` descreve a condição de entrada, a ação e o resultado esperado por extenso, em vez de um rótulo curto, facilitando entender o que quebrou só lendo o nome do teste que falhou.

### Política de regressão

Todo bug encontrado em produção deve ganhar um teste de regressão antes de ser fechado. Bugs já cobertos:

- **Migração 032**: score congelado após remoção da coluna `geometry` → `calculateScore` funciona sem a coluna `geometry`
- **Regra 3**: ruído de 0,05mm disparando crítico → `rain_1h < 1mm` não dispara `auto_critical`
- **`mergeNewerScores`**: score antigo sobrescrevia novo via Realtime → score mais recente sempre vence por `calculated_at`
- **`getAlignment`**: Crítico+Grave aparecia como "Diverge levemente" → mapeamento explícito por par de categorias
- **MERGE estagnado** (Naviraí/Itaquiraí): `rain_72h`/`rain_peak_3h` travados por dias com `fetched_at` "fresco" → `getBestRainData()` prioriza Open-Meteo quando `last_changed_at` passa de 24h (ver [Score Model](Score-Model))
- **`rainLabel`** (`HourlyForecast.tsx`): chuva fraca real (0,1-0,49mm) aparecia como "0mm" → valores abaixo de 1mm mostram "<1mm" em vez de arredondar pra zero com a unidade
- **Métricas de `/analise`**: "Cobertura de dados" media `data_level='full'` (~0%) divergindo da própria tabela expandida (~100%) → unificado pra medir cobertura de score (`city_risk_summary`) nos dois lugares; "Taxa média de confirmação" mostrava percentual com 1 único relato → exige 5+ relatos com reação, senão mostra "—" (`formatTaxaConfirmacao`, `lib/analiseMetrics.ts`)

### O que ainda não tem cobertura automatizada

- Endpoints de API (requerem banco de dados real ou mock)
- Componentes React (requerem setup de `@testing-library/react`)
- Scripts Python de pré-processamento
- Fluxo completo do cron (integração)

### Próximas adições recomendadas

- Testes de integração para `/api/neighborhoods` e `/api/municipalities`
- Testes de componente para `DetailPanel` e `ReportLayer`
- Testes E2E para fluxo de criação de relato (Playwright) — ainda não implementados, mas os componentes do painel de bairro já têm `data-testid` (`detail-panel`, `forecast-tab-hours`, `forecast-tab-days`, `risk-factors`, `score-history`) preparados pra quando isso for escrito

## Validações manuais realizadas

Além dos testes automatizados acima, o projeto mantém um conjunto de práticas de verificação manual, aplicadas de forma consistente a cada mudança — sobretudo onde a suíte automatizada ainda não chega (UI, performance de banco, segurança ao vivo, validação do modelo contra eventos reais).

### Verificação de UI/frontend

Toda mudança visual ou de comportamento no app é verificada ao vivo num navegador antes de ser considerada pronta: build de desenvolvimento rodando, interação real (clique, navegação, resize pra mobile/desktop), inspeção de rede/console pra erros, e nos casos relevantes screenshot como evidência. Cobre o caminho feliz e casos de borda diretamente relacionados à mudança (ex: sobreposição de elementos em viewport mobile, estado logado/deslogado).

**Limitação conhecida**: essa verificação é manual e não fica registrada como regressão automática — uma mudança futura pode quebrar algo que foi verificado manualmente antes, sem nenhum alarme automático.

### Verificação de performance de banco

Mudanças em query (novos índices, reescrita de `JOIN`, etc.) são verificadas com `EXPLAIN ANALYZE` direto no Postgres de produção antes e depois da mudança, comparando `Seq Scan` vs `Index Scan`, tempo de execução e buffer hits. Foi assim que a troca de `latest_risk_scores` (view) por `LEFT JOIN LATERAL` no endpoint de viewport foi validada (~28x mais rápido, mesmo índice, mesmo dado) — ver [Architecture](Architecture).

### Verificação de mudanças de SQL/migração

Mudanças em comportamento de `UPSERT`/`ON CONFLICT` (ex: a cláusula condicional do `merge_cache`, ver [Architecture](Architecture)) são testadas ao vivo contra produção antes de entrar no pipeline real: uma célula descartável fora do bbox nacional é inserida, atualizada com o mesmo valor (esperando 0 linhas afetadas) e com valor diferente (esperando 1 linha afetada), depois removida — confirma o comportamento exato do Postgres pro caso em questão em vez de assumir pela leitura da query.

### Verificação de segurança

Achados de segurança (ver [Security](Security)) foram confirmados **ao vivo contra a REST API real do Supabase** com a anon key pública, não só por leitura de código: criar um registro de teste, consultar com a anon key, confirmar que a policy de RLS se comporta como esperado (ou não). Testes de escrita/exclusão usam dados de teste criados e removidos logo em seguida — nenhum dado real de usuário é tocado.

### Validação do modelo de risco

Duas formas distintas, além dos casos sintéticos já cobertos por `tests/unit/score.test.ts`:

- **Eventos reais**: comparação entre o que o modelo calculou e o que de fato aconteceu (fontes: Defesa Civil/STTU, INMET, notícia local) em eventos de chuva forte já ocorridos — ver [Score Model](Score-Model) pra validações específicas (Natal, Rio Grande do Sul).
- **`/analise`** (feature do produto, não um teste): compara relatos da comunidade com o score do modelo pro mesmo local/período — funciona como uma forma contínua e ao vivo de detectar divergência sistemática entre o que o modelo prevê e o que as pessoas realmente observam.

### Limitações que seguem só manuais

- Nenhum teste de carga/stress formal — os números de performance conhecidos (tempo de ciclo do cron, tamanho de payload) vêm de medição ao vivo em produção ou de teste manual pontual, não de um benchmark repetível.
- Nenhuma verificação automática de que o `EXPLAIN ANALYZE` de uma query continua bom depois de uma mudança de schema — depende de alguém lembrar de rodar de novo.

Ver [Roadmap](Roadmap) pra prioridade relativa de endereçar isso.
