# Roadmap

O que falta, organizado por urgência. Reflete o estado real do projeto — itens resolvidos desde a última revisão foram removidos, não só marcados como feitos.

## Curto prazo (pós-deploy)

- **Maré**: CPTEC/INPE segue inativo, sem alternativa estruturada encontrada até agora (webservice da Marinha descontinuado em 2018; PDF anual por estação tecnicamente parseável, mas as páginas de listagem do ano corrente retornam 403/WAF). Vale revisitar periodicamente se o CPTEC ou a Marinha mudarem a forma de publicar o dado.
- **Renovação do plano Business da WeatherAPI.com** — decidir se renova (cota bem maior que o gratuito) ou se o app continua só com a cota gratuita da Open-Meteo + fallback gratuito da WeatherAPI como camada de emergência.
- **Notificações push**: schema já existe (`notifications`), UI e lógica de envio não implementadas.
- **Suíte de testes automatizados**: hoje a verificação é toda manual (ver [Testing](Testing)) — o maior ponto cego é regressão silenciosa em `lib/score.ts`/`lib/weather.ts` sem nenhum teste rodando em CI.

## Médio/longo prazo

- **Atualizar o Next.js** — versão atual (14.2.35) tem advisories de segurança conhecidas (ver [Security](Security)). Bloqueado hoje por incompatibilidade entre `next-pwa` (parado, injeta config de webpack) e o Turbopack (bundler padrão desde o Next 16). Caminho: trocar `next-pwa` por uma alternativa mantida (ex: `@ducanh2912/next-pwa`) ou gerar o service worker manualmente, e só então revisitar a versão do Next.
- **CSP (Content Security Policy) completo** — `next.config.mjs` já define `X-Frame-Options`/`X-Content-Type-Options`/`Referrer-Policy`/`Permissions-Policy` (ver [Security](Security)), mas nenhuma política de CSP ainda.
- **Calibrar os pesos regionais de verdade** — a estrutura já existe (`lib/scoreConfig.ts`, 5 regiões, ver [Score Model](Score-Model)), mas os valores continuam idênticos entre elas. Calibrar de fato (ex: `rain_72h` maior no Sul pra chuva frontal) exige um meteorologista/hidrólogo revisando o comportamento de cada regime, não é uma decisão só de código.
- **Investigar evento de Natal não confirmado** — um ciclo recente mostrou Natal majoritariamente em atenção/crítico sem alagamento visível relatado presencialmente (ver [Fontes e Referências](Fontes-e-Referencias)). Cruzar com registros da Defesa Civil pra decidir se foi lag do modelo (chuva acumulada de dias anteriores ainda pesando) ou superestimação real — o resultado dessa investigação é insumo direto pra calibração regional acima.
- **Investigar a causa exata das falhas pontuais do `fetch_merge_cptec.py`** — o script já travou no meio da gravação em pelo menos uma execução real sem deixar um traceback acessível (sem acesso a `GITHUB_TOKEN` pra baixar o log da Action no momento em que isso foi percebido). `update_scores` corretamente pulou o ciclo nesse caso (proteção via `needs`), mas vale entender a causa raiz pra não depender só dessa rede de segurança.
- **Validação histórica sistemática** — a validação hoje é qualitativa e pontual (eventos específicos como Natal e a frente fria do RS). Uma validação estatística de verdade precisaria de eventos históricos com granularidade de bairro, que `historical_events` não tem hoje (granularidade de cidade).
- **Integração com a API horária do INMET** (exige token, processo de acesso não resolvido) — pluviômetro real complementar ao MERGE, que já incorpora dado do INMET indiretamente.
- **Shapefile de bairro real para São Paulo, Campinas e Sorocaba** — sem fonte pública disponível hoje; reavaliar se uma fonte oficial surgir.
- **Hidrografia local do Ceará (IPECE)** — geoportal inacessível durante toda a tentativa, nunca chegou a ser baixada.
- **Hidrografia local da Paraíba (AESA)** — já baixada, mas o cruzamento com a BHO nacional (que já cobre 100% de PB) nunca foi concluído.

## Riscos aceitos, não roadmap

Alguns itens documentados em [Security](Security) são trade-offs deliberados, não trabalho pendente: `IP_HASH_SALT` como salt único não rotacionado, e o `LIMIT` de `/api/reports?state=` interpolado como constante do código. Não estão nesta lista porque a decisão já foi tomada — reavaliar só se o contexto mudar (ex: o salt vazar, ou o limite passar a vir de input do usuário).
