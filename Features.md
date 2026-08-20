# Features

O que o Chuvarada faz, feature por feature. Pra como cada uma é implementada por trás, ver [Architecture](Architecture); pra o modelo de risco em si, ver [Score Model](Score-Model).

## Mapa de risco

- Mapa do Brasil inteiro (Leaflet + tiles CartoDB, Voyager por padrão), com 3 modos que trocam automaticamente conforme o zoom:
  - **Heatmap** (zoom < 7): 1 polígono municipal bem translúcido por cidade, colorido pelo pior nível entre seus bairros.
  - **Município** (zoom 7–10): mesmos polígonos, mais opacos, com tooltip de nome/nível no hover.
  - **Bairro** (zoom ≥ 10): polígonos de bairro reais — clicar abre o painel de detalhe.
- Cores por nível (5, ver [Score Model](Score-Model) pros limiares): verde `#2a9d72` (normal), amarelo `#ffe066` (atenção), laranja `#d95f02` (moderado), vermelho `#d64045` (alto), roxo `#7b2d8b` (crítico).
- Alternância de camada de mapa: toggle só-ícone com tooltip (🌙 modo escuro / ☀️ modo claro) no canto superior direito, sem texto do nome do modo visível no mapa. Modo Claro (CartoDB Voyager — abre por padrão) e Modo Escuro (CartoDB `dark_all`). Entrar no modo de relato força o Modo Claro (útil se a pessoa tiver trocado manualmente pro tema escuro, que dificulta reconhecer ruas/referências pra marcar o local exato) e volta pro modo anterior ao sair — a menos que a pessoa já tenha trocado de camada manualmente durante o relato, caso em que a escolha dela é respeitada.
- Atualização em tempo real via Supabase Realtime: bairros visíveis recalculados pelo cron aparecem com a cor nova sem precisar recarregar a página.
- Sem controle de zoom (+/-) no mobile — a pinça já é nativa lá, e o controle só ocuparia espaço disputando canto com outros botões. Aparece normalmente no desktop.

## Painel de detalhe do bairro

- Ao clicar num bairro: score atual (escala 1-10, 5 níveis), nível, fatores de risco (breakdown das 7 variáveis que entraram no cálculo — incluindo 🌱 Umidade do solo, ver [Score Model](Score-Model) — com barra colorida pelo nível do bairro e o desvio da chuva 72h atual contra a média histórica do mesmo período em anos anteriores), gráfico de histórico recente do score (últimas 24h).
- Duas abas de previsão: **Próximas horas** (clima hora a hora, ~12h — chuva fraca abaixo de 1mm mostra "<1mm" em vez de arredondar pra "0mm") e **Próximos dias** (aba padrão — risco de alagamento previsto pros próximos 7 dias por bairro, com nível de confiança decrescente por dia, ver [Score Model](Score-Model) e [APIs](APIs) pro endpoint `GET /api/forecast/[neighborhoodId]`).
- Indicação visual quando o bairro é uma aproximação por distrito/subdistrito administrativo (não tem nome de bairro real no Censo).

## Busca

- Busca de cidade ou bairro pelo nome, com voo direto (`flyTo`) pro local encontrado no mapa.

## Relatos da comunidade

- Qualquer pessoa pode marcar um ponto de alagamento no mapa (modo relato, cursor crosshair), com gravidade leve/moderado/grave e descrição opcional.
- Relatos existentes aparecem no mapa como pins e podem ser confirmados ou negados por outros usuários.
- Relato guarda o score/nível do modelo no momento em que foi criado, pra permitir cruzamento posterior entre "o que a comunidade viu" e "o que o modelo calculou" — ver `/analise`.
- Duração antes de expirar varia por gravidade: leve = 30min, moderado = 1h30, grave = 3h. Cada confirmação de outro usuário estende a expiração em +15min, até um teto de +2h — recompensa relatos validados pela comunidade sem deixar um relato "vivo" indefinidamente.
- Relatos expiram automaticamente (job de limpeza no cron de scores); usuário autenticado pode marcar o próprio relato como resolvido.
- Suporta relato anônimo (rate limit de 3/hora por IP, sem exigir login) e autenticado (10/hora, aparece em "Meus relatos" no perfil) — o limite mais alto de quem tem conta reflete a fricção extra de criar uma conta real, não ausência de limite.

## Favoritos

- Bairros favoritos ficam salvos por usuário (`user_favorites`) e disponíveis em `/favoritos`.
- O app abre direto no bairro favorito ao entrar, se houver um.

## Autenticação

- Cadastro/login por e-mail e senha via Supabase Auth.
- Funcionalidades que não exigem login (ver mapa, criar relato anônimo) continuam acessíveis sem conta — autenticação é opcional, não uma barreira de entrada.

## `/perfil`

- Favoritos (cada um com o badge de risco atual do bairro, não só o nome), relatos feitos pelo próprio usuário (inclusive expirados/resolvidos) e um canal de sugestões.

## Sugestões

- Modal compartilhado (acessível de `/perfil` e `/como-funciona`) pra enviar sugestão categorizada: bug, funcionalidade, dado ou cobertura geográfica, com e-mail de contato opcional.

## `/sugestoes` (interna, protegida por senha)

- Página administrativa — não faz parte da navegação pública do app — pra ver e triar todas as sugestões enviadas por todos os usuários, atualizar status (aberta/em análise/resolvida) e remover. Pede senha (`ADMIN_PASSWORD`) antes de mostrar qualquer dado — ver [Security](Security).

## `/analise`

- Comparação entre os relatos da comunidade e o que o modelo calculou pro mesmo local/período — a forma mais direta de ver se o modelo está acertando na prática, não só em teste sintético.
- Protegida por senha (`ADMIN_PASSWORD`) — ver [Security](Security) pro recorte exato de o que fica atrás da senha.
- Filtros por Brasil inteiro, região (Norte/Nordeste/Sudeste/Sul/Centro-Oeste) ou estado individual, com intervalo de datas.
- Cards de métrica clicáveis (Total de relatos, Divergências encontradas, Eventos críticos, Cobertura de dados) expandem um painel de detalhe na própria página — lista paginada de relatos, tabela de divergências ordenada por gravidade, episódios críticos agrupados por bairro com duração, e cobertura por estado. O card de Usuários ativos rola até a seção já existente em vez de duplicar. "Cobertura de dados" mede % de cidades ativas com score calculado (`city_risk_summary`) — mesma definição usada na tabela expandida por estado.
- Usuários mais ativos no período, com taxa de confirmação da comunidade — o card "Taxa média de confirmação" só mostra percentual com 5 ou mais relatos com reação; abaixo disso mostra "—" pra não sugerir precisão estatística que a amostra não sustenta.
- Bairros com mais eventos críticos no período selecionado.

## `/como-funciona`

- Explicação do modelo de risco em linguagem acessível, sem jargão técnico — pensada pro cidadão comum, não pra quem já leu esta Wiki.
- Redesenhada (agosto/2026): hero + 7 seções (fontes de dados, cálculo do score, níveis de risco, previsão de 7 dias, relatos da comunidade, limitações honestas, instalação PWA) + CTA final, sobre o design system shadcn/ui. Sem numeração visível nas seções — a ordem é sequencial mas não é o tipo de conteúdo que se beneficia de rótulo "01/02/03".

## Notificações push

- Disponível para usuários autenticados com bairros favoritos.
- Requer permissão do browser (prompt nativo) — ativado/desativado em `/perfil`.
- Notifica quando um bairro favorito muda para atenção ou crítico.
- Funciona mesmo com o app fechado, via service worker (`worker/index.js`).
- Tecnologia: Web Push API + VAPID (ver [Stack](Stack) e [APIs](APIs)) — chaves VAPID já configuradas no ambiente de produção.
- iOS: requer instalação como PWA (Add to Home Screen) — Safari não entrega push a sites abertos só no navegador.
- Android: funciona no Chrome sem precisar instalar.

## PWA (Progressive Web App)

- Instalável como app nativo (ícone na tela inicial, sem barra de navegador) em Android, iOS e desktop.
- Service worker desabilitado em desenvolvimento, ativo em produção via `next-pwa`.

## Transparência sobre limitações

- O rodapé e a página `/como-funciona` admitem abertamente o que o modelo não cobre (sem dado de bueiro/galeria pluvial, maré em rollout parcial via TideCheck — ver [Home](Home) —, distrito em vez de bairro em algumas cidades) — ver [Cobertura](Cobertura) pro detalhamento completo.
