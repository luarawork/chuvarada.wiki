# Security

Modelo de segurança atual do Chuvarada. Esta página descreve o **estado corrente**, não uma auditoria histórica — pro relatório completo com achados, evidências e o processo de correção, ver `docs/relatorio_vulnerabilidades.md` no repositório principal.

## RLS (Row Level Security)

- **Leitura pública** nas tabelas de dado geoespacial/clima/score: `cities`, `neighborhoods`, `risk_scores`, `risk_events`, `tide_cache`, `weather_cache`, `merge_cache`, `historical_events`, `municipalities` — nenhuma tem policy de escrita pública (escrita em lote passa pelo pool `pg` server-side, que bypassa RLS).
- **Relatos e sugestões**: leitura pública condicional (`user_reports` só mostra `status='active'` pra quem não é o dono), inserção anônima permitida (com rate limit, ver abaixo), atualização restrita ao próprio dono (`auth.uid() = user_id`).
- **`report_reactions`**: sem nenhuma policy de leitura — corrigido depois de confirmar que a policy anterior (`using (true)`) expunha `user_id`/`ip_hash` de qualquer usuário publicamente via REST. O app nunca precisou ler essa tabela do cliente (só os contadores já agregados em `user_reports`), então RLS sem policy de select é o estado correto, não um bug.
- **`system_locks`, `cron_run_stats`, `city_risk_summary`**: RLS habilitado sem nenhuma policy — inacessíveis via REST pra qualquer chamador client-side (mais restritivo que "leitura pública", é leitura zero). Só acessadas server-side via pool `pg`.
- **`user_favorites`, `notifications`**: restritas a `auth.uid() = user_id`.

Ver [Database](Database) pra detalhamento tabela por tabela.

## Autenticação do cron

Os 3 endpoints de cron (`/api/cron/scores`, `/api/cron/weather`, `/api/cron/update`) exigem `Authorization: Bearer <CRON_SECRET>` com comparação **fail-closed** (se `CRON_SECRET` não estiver configurada no ambiente, o endpoint rejeita — não autentica por acidente) e **timing-safe** (não vaza informação do segredo por diferença de tempo de comparação byte a byte).

`GET /api/health` segue o mesmo padrão: sem o header correto, devolve só um status básico; com ele, o detalhe completo (consumo de cota por API, distribuição do último ciclo).

## Autenticação de `/sugestoes`

A página interna `/sugestoes` (lista todas as sugestões de todos os usuários — ver [Features](Features)) é protegida por `ADMIN_PASSWORD`, comparada no mesmo padrão fail-closed/timing-safe do `CRON_SECRET` (`verifyAdminPassword` em `lib/auth.ts`): sem a variável configurada no ambiente, o acesso é negado por padrão, não liberado por acidente.

- O cliente envia a senha no header `x-admin-password`; os 3 endpoints envolvidos (`GET /api/suggestions/all`, `PATCH`/`DELETE /api/suggestions/[id]`) checam esse header antes de qualquer leitura ou escrita — o pedido original só mencionava proteger a leitura, mas deixar as rotas de mutação abertas anularia o propósito da senha.
- A senha em si fica em `sessionStorage` no navegador (não um simples booleano "autenticado") pra poder ser reenviada em cada requisição subsequente — some ao fechar a aba.
- Esses endpoints usam o client admin (`SUPABASE_SERVICE_KEY`) pra ler/atualizar sugestões de qualquer usuário, já que a RLS de `user_suggestions` restringe cada um às próprias (ver [Database](Database)) — a senha é o que protege esse bypass de RLS, não uma camada opcional.

## Autenticação de `/analise`

Mesmo padrão de `/sugestoes` acima (`ADMIN_PASSWORD`, `verifyAdminPassword`, senha em `sessionStorage`), mas com um recorte diferente: `/analise` **não é uma página administrativa** — é a comparação relatos-vs-modelo, um recurso do produto (ver [Features](Features)). A senha protege só o carregamento da própria página (`POST /api/analise/verify-password`); os endpoints de dado que ela consome (`/api/history`, `/api/reports`, `/api/analise/metrics`, `/api/analise/active-users`) continuam **sem exigir a senha**, porque são compartilhados com partes públicas do app (ex: `/api/reports` também alimenta os pins de relato no mapa) — gateá-los quebraria essas outras features. Ou seja: a senha impede o acesso casual à página em si, mas não é uma barreira de API completa como em `/sugestoes`.

## Rate limiting

- **Relatos/reações/sugestões anônimos**: limitados por IP (`lib/reportRateLimit.ts`), usando o **último** IP da cadeia `X-Forwarded-For` (o mais próximo do proxy confiável da plataforma de deploy, não o primeiro — que o cliente pode forjar livremente).
- **Relatos/reações/sugestões autenticados**: também têm rate limit (não ficam sem limite só por terem conta — criar conta programaticamente não é uma barreira significativa por si só).
- **Clima (Open-Meteo/WeatherAPI)**: `DailyRateLimiter` interno com teto abaixo da cota real de cada provedor — ver [Stack](Stack).
- **GETs de leitura pública** (`/api/neighborhoods`, `/api/municipalities`, etc.): sem throttle próprio, mas protegidos por `LIMIT` nas queries — não são consultas "infinitas", ainda que nada impeça bater no endpoint repetidamente. Aceito como risco baixo pro modelo de ameaça atual.

## Validação de input

- Parâmetros de bbox, datas, coordenadas e identificadores validados antes de entrar em query (formato, range, tipo).
- `/api/history`: `state` validado como 2 letras maiúsculas antes de virar parte da chave no Backblaze B2; consulta ao Supabase (`<48h`) tem teto explícito de linhas.
- Mensagens de erro voltadas ao cliente não expõem detalhe interno (nome de coluna/constraint do Postgres, stack de biblioteca) — erros são normalizados antes de sair pro JSON de resposta.

## Headers de segurança

`next.config.mjs` define `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` e `Permissions-Policy` em todas as respostas — o app não é mais embedável num iframe de terceiro sem controle, e ganha as proteções básicas de MIME-sniffing/referrer.

## O que já era seguro por padrão (confirmado, não precisou de correção)

- **XSS**: nenhum `dangerouslySetInnerHTML`/`innerHTML` no projeto. O único lugar que monta HTML por string (popup de relato no mapa) escapa a descrição do usuário explicitamente antes de interpolar.
- **`risk_scores`**: RLS sem nenhuma policy de escrita — confirmado que INSERT direto com a anon key é rejeitado.
- **`user_reports`**: sem policy de DELETE — ninguém apaga relato via REST, nem o próprio dono.

## Riscos aceitos (documentados, não corrigidos)

- **`IP_HASH_SALT` é um salt único, nunca rotacionado.** Aceitável hoje porque o hash nunca é comparado/exposto em lugar nenhum — mas se esse salt específico vazar algum dia, o histórico de `ip_hash` já gravado vira reversível por força bruta. Não urgente, documentado como trade-off.
- **`LIMIT` de `/api/reports?state=` interpolado como constante do código** (nunca vem de input do usuário) em vez de bind parameter — seguro hoje, mas é um padrão frágil se algum dia alguém trocar por um valor vindo de request sem perceber o precedente.

## Testes automatizados

Regras de negócio sensíveis (modelo de risco, expiração/peso de relatos, alinhamento relato-vs-modelo, salvaguarda de MERGE estagnado) têm 39 testes automatizados — ver [Testing](Testing) pra cobertura detalhada. Rate limiting e autenticação de cron/admin ainda dependem de verificação manual (ver seção de validações manuais em [Testing](Testing)).

## Item em aberto: versão do Next.js

O projeto roda Next.js 14.2.35, com advisories conhecidas de segurança (`npm audit`) nessa versão e em dependências do `next-pwa`. Uma tentativa de atualizar pra uma versão mais recente foi revertida: a versão nova troca o bundler padrão pra Turbopack, e `next-pwa` (última versão publicada, sem releases recentes) só funciona injetando uma config de `webpack()` customizada — as duas coisas não são compatíveis sem trocar o gerador de service worker primeiro. Ver [Roadmap](Roadmap) pro caminho de atualização (trocar `next-pwa` por uma alternativa mantida, ou gerar o service worker manualmente, antes de revisitar a versão do Next).
