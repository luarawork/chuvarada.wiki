# Testing

**Honestidade primeiro**: este projeto não tem uma suíte de testes automatizados (sem Jest/Vitest/Playwright configurado, nenhum arquivo `*.test.*`/`*.spec.*` no repositório). O que existe é um conjunto de práticas de verificação manual, aplicadas de forma consistente a cada mudança. Esta página documenta o que é essas práticas cobrem e onde a cobertura é mais fraca — pra alguém decidir com informação real se/quando vale a pena investir numa suíte automatizada (ver [Roadmap](Roadmap)).

## Verificação de UI/frontend

Toda mudança visual ou de comportamento no app é verificada ao vivo num navegador antes de ser considerada pronta: build de desenvolvimento rodando, interação real (clique, navegação, resize pra mobile/desktop), inspeção de rede/console pra erros, e nos casos relevantes screenshot como evidência. Cobre o caminho feliz e casos de borda diretamente relacionados à mudança (ex: sobreposição de elementos em viewport mobile, estado logado/deslogado).

**Limitação conhecida**: essa verificação é manual e não fica registrada como regressão automática — uma mudança futura pode quebrar algo que foi verificado manualmente antes, sem nenhum alarme automático.

## Verificação de performance de banco

Mudanças em query (novos índices, reescrita de `JOIN`, etc.) são verificadas com `EXPLAIN ANALYZE` direto no Postgres de produção antes e depois da mudança, comparando `Seq Scan` vs `Index Scan`, tempo de execução e buffer hits. Foi assim que a troca de `latest_risk_scores` (view) por `LEFT JOIN LATERAL` no endpoint de viewport foi validada (~28x mais rápido, mesmo índice, mesmo dado) — ver [Architecture](Architecture).

## Verificação de mudanças de SQL/migração

Mudanças em comportamento de `UPSERT`/`ON CONFLICT` (ex: a cláusula condicional do `merge_cache`, ver [Architecture](Architecture)) são testadas ao vivo contra produção antes de entrar no pipeline real: uma célula descartável fora do bbox nacional é inserida, atualizada com o mesmo valor (esperando 0 linhas afetadas) e com valor diferente (esperando 1 linha afetada), depois removida — confirma o comportamento exato do Postgres pro caso em questão em vez de assumir pela leitura da query.

## Verificação de segurança

Achados de segurança (ver [Security](Security)) foram confirmados **ao vivo contra a REST API real do Supabase** com a anon key pública, não só por leitura de código: criar um registro de teste, consultar com a anon key, confirmar que a policy de RLS se comporta como esperado (ou não). Testes de escrita/exclusão usaram dados de teste criados e removidos na mesma sessão — nenhum dado real de usuário foi tocado.

## Validação do modelo de risco

Duas formas distintas, nenhuma delas um "teste automatizado" no sentido de CI:

- **Eventos reais**: comparação entre o que o modelo calculou e o que de fato aconteceu (fontes: Defesa Civil/STTU, INMET, notícia local) em eventos de chuva forte já ocorridos — ver [Score Model](Score-Model) pra validações específicas (Natal, Rio Grande do Sul).
- **Casos sintéticos**: valores de entrada montados à mão (`rain_1h=40, rain_72h=80...`) pra confirmar que o cálculo do score responde como esperado nos extremos e nos limiares de classificação.
- **`/analise`** (feature do produto, não um teste): compara relatos da comunidade com o score do modelo pro mesmo local/período — funciona como uma forma contínua e ao vivo de detectar divergência sistemática entre o que o modelo prevê e o que as pessoas realmente observam.

## O que não tem cobertura sistemática hoje

- Nenhum teste de regressão automatizado pra lógica de negócio (`lib/score.ts`, `lib/weather.ts`, camadas de fallback) — uma mudança nos pesos ou na normalização depende de revisão manual + os casos sintéticos acima, não de uma suíte que rode em CI a cada PR.
- Nenhum teste de carga/stress formal — os números de performance conhecidos (tempo de ciclo do cron, tamanho de payload) vêm de medição ao vivo em produção ou em teste manual pontual, não de um benchmark repetível.
- Nenhuma verificação automática de que o `EXPLAIN ANALYZE` de uma query continua bom depois de uma mudança de schema — depende de alguém lembrar de rodar de novo.

Ver [Roadmap](Roadmap) pra prioridade relativa de endereçar isso.
