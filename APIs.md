# Fontes de Dados e Integrações

Esta página cobre duas coisas distintas: os **endpoints da própria aplicação** (o que `app/api/` expõe) e as **integrações externas** que o Chuvarada consome (MERGE/CPTEC, Open-Meteo, etc.).

## Endpoints da aplicação

Todos em `app/api/`. A maior parte da escrita/leitura privilegiada passa por pool `pg` direto (bypassa RLS); leitura pública comum usa `supabase-js` normalmente. Exceção: os endpoints admin de `/sugestoes` usam `SUPABASE_SERVICE_KEY` (client admin do `supabase-js`), porque precisam ler/atualizar sugestões de qualquer usuário, não só as do dono da sessão.

| Método + rota | Params | Autenticação | O que faz |
|---|---|---|---|
| `GET /api/neighborhoods` | `north/south/east/west` (bbox) ou `id` | Nenhuma (leitura pública) | Bairros visíveis no viewport + score mais recente de cada um (`LEFT JOIN LATERAL`) |
| `GET /api/municipalities` | `north/south/east/west` (bbox) | Nenhuma (leitura pública) | Polígonos municipais simplificados + agregado (`city_risk_summary`) pros modos heatmap/município |
| `GET /api/score` | `neighborhoodId` | Nenhuma (leitura pública) | Score atual + dados do bairro (usado ao abrir o painel de detalhe) |
| `GET /api/forecast` | `lat`, `lng` | Nenhuma (leitura pública) | Previsão do tempo (atual + ~12h) pro painel de detalhe — sem cache/tabela, direto na API de clima |
| `GET /api/weather` | `cityId`, `lat`, `lng` | Nenhuma (leitura pública) | Clima da célula geográfica mais próxima (cache) |
| `GET /api/tide` | `cityId`, `tideCode` | Nenhuma (leitura pública) | Nível de maré atual (fallback neutro enquanto o CPTEC estiver inativo — ver abaixo) |
| `GET /api/history` | `state`, `date`, `neighborhood_id` | Nenhuma (leitura pública) | Histórico de score — Supabase pras últimas 48h, Backblaze B2 pra além disso |
| `GET /api/reports` | bbox | Nenhuma (leitura pública, só relatos `status='active'`) | Lista relatos da comunidade no viewport |
| `POST /api/reports` | body (lat/lng/severity/description) | Opcional (`Authorization: Bearer <token>` do Supabase Auth, ou anônimo com rate limit por IP) | Cria um relato de alagamento |
| `POST /api/reports/[id]/react` | body (`confirm`/`deny`) | Opcional (mesma regra acima) | Confirma ou nega um relato existente |
| `POST /api/suggestions` | body (type/description/contact_email) | Opcional (mesma regra acima) | Envia sugestão (bug/funcionalidade/dado/cobertura) |
| `POST /api/push/subscribe` | body (`subscription: {endpoint, keys:{p256dh,auth}}`, `neighborhoodIds` ≤200) | `Authorization: Bearer <token>` do Supabase Auth (obrigatório — subscription sempre atrelada a favoritos de um usuário) | Salva/atualiza a subscription de push do browser (`upsert` por `endpoint`) |
| `DELETE /api/push/subscribe` | body (`endpoint`) | `Authorization: Bearer <token>` do Supabase Auth (obrigatório) | Remove a subscription do usuário autenticado |
| `POST /api/push/send` | body (`neighborhoodId`, `level`, `neighborhoodName`, `cityName`) | `Authorization: Bearer <CRON_SECRET>` | Envia notificação push a quem tem esse bairro favoritado com `notify_on_attention`/`notify_on_critical` ativo; remove subscriptions que respondem HTTP 410 (expiradas/revogadas) |
| `GET /api/suggestions/all` | — | `x-admin-password: <ADMIN_PASSWORD>` | Lista todas as sugestões de todos os usuários — usado pela página interna `/sugestoes` (ver [Features](Features) e [Security](Security)) |
| `PATCH /api/suggestions/[id]` | body (`status`) | `x-admin-password: <ADMIN_PASSWORD>` | Atualiza o status de uma sugestão (open/in_review/resolved) |
| `DELETE /api/suggestions/[id]` | — | `x-admin-password: <ADMIN_PASSWORD>` | Remove uma sugestão |
| `GET /api/cron/scores` | — | `Authorization: Bearer <CRON_SECRET>` | Cron A — recalcula `risk_scores` a partir do cache já existente, sem chamar API de clima |
| `POST /api/cron/scores/emergency` | body (`cells: {grid_lat, grid_lng}[]`, máx. 500) | `Authorization: Bearer <CRON_SECRET>` | Recalcula na hora só os bairros perto das células informadas — disparado por `fetch_merge_cptec.py` quando detecta chuva intensa (`rain_72h > 100mm` ou `rain_peak_3h > 30mm`), sem esperar o próximo ciclo horário do Cron A |
| `GET /api/cron/weather` | — | `Authorization: Bearer <CRON_SECRET>` | Cron B — atualiza `weather_cache` aos poucos, em lotes |
| `GET /api/cron/update` | — | `Authorization: Bearer <CRON_SECRET>` | Cron único original — **depreciado**, mantido só como fallback manual (ver [Architecture](Architecture)) |
| `GET /api/health` | — | `Authorization: Bearer <CRON_SECRET>` pra detalhe completo; sem header devolve só status básico | Consumo de cota das APIs de clima e distribuição por camada de fallback do ciclo mais recente |

Fora de `app/api/`: `get_db_size()` é uma função RPC do próprio Postgres (`security definer`, `grant execute` pra `anon`), chamada via `POST .../rest/v1/rpc/get_db_size` — não por um endpoint da aplicação, mas pela Action `monitor-database.yml` (ver [Architecture](Architecture) e [Database](Database)).

## Status resumido

| Fonte | Status |
|---|---|
| MERGE/CPTEC (chuva acumulada/pico) | ✅ Ativo — principal em todo o país |
| Open-Meteo (clima secundário) | ✅ Ativo — camada 1 |
| WeatherAPI.com | ✅ Ativo — camada 2 (fallback de emergência) |
| CPTEC/maré | 🔴 **Inativo** — fallback neutro (0,5) |
| WorldTides (maré, fallback pro CPTEC) | 🟡 **Configurada parcialmente** — VAPID keys (notificações push) já na Vercel; ainda aguardando conta/chave da própria WorldTides |
| INMET (API horária) | ⛔ Não integrado — token necessário |
| ANA/BHO, IBGE, NASA SRTM | ✅ Ativo — base geográfica de todo o país |

## MERGE/CPTEC — precipitação (fonte principal)

**Status: ATIVO**

Funde estimativas do satélite GPM/IMERG-Late com a rede de pluviômetros do INMET, publicado pelo CPTEC/INPE.

- URL base: `https://ftp.cptec.inpe.br/modelos/tempo/MERGE/GPM/`
- Formato: GRIB2 (lido com `rasterio`)
- Resolução: ~0,1° (~10km) · Latência: ~3,5h (produto Late Run)
- Cobertura: Brasil inteiro · Autenticação: nenhuma (diretório HTTPS público)
- `scripts/python/fetch_merge_cptec.py`, rodando a cada hora via GitHub Actions, grava em `merge_cache` — **167.025 células** por execução (bbox `-74,0` a `-31,5` de longitude, `-33,8` a `5,5` de latitude, grade de 0,1°).
- UPSERT condicional: o `INSERT ... ON CONFLICT DO UPDATE` só reescreve uma linha quando `rain_72h`/`rain_peak_3h`/`is_near_neighborhood` mudam de verdade (`WHERE ... IS DISTINCT FROM ...`) — como o MERGE DAILY só publica 1x/dia mas o cron roda de hora em hora, a maioria das células fica sem mudança de uma execução pra outra; sem essa condição, cada execução gerava uma tupla morta por célula mesmo sem dado novo (ver [Database](Database) e [Architecture](Architecture)).
- Roda **antes** do cron de scores no mesmo workflow (`needs: update_merge`) — corrige a race condition do incidente de Natal: rodar os dois em paralelo fazia parte dos bairros lerem célula já atualizada, parte lerem célula ainda não tocada nessa rodada.
- Dificuldade encontrada: um quadrante do Maranhão baixou truncado uma vez (HTTP 200 mas arquivo cortado) — corrigido com validação completa do raster antes de mesclar.
- **Falha pontual observada em produção**: o script já travou no meio da gravação de um ciclo (upload parcial de `merge_cache`, sem completar todas as ~167 mil células) — `update_scores` corretamente pulou esse ciclo (`needs: update_merge` falho), evitando recalcular sobre cache pela metade. Causa raiz exata ainda não confirmada (ver [Roadmap](Roadmap)).

Variáveis fornecidas: `rain_72h` (soma dos últimos 3 arquivos DAILY), `rain_peak_3h` (máximo horário dos últimos 3 arquivos HOURLY_NOW).

**Validação com evento real** — Natal: MERGE registrou 127-147mm/72h contra ~30mm do Open-Meteo no mesmo período; o MERGE estava correto (17 pontos de alagamento confirmados pela STTU). Ver [Score Model](Score-Model) pra validação completa.

## Open-Meteo — variáveis secundárias

**Status: ATIVO (camada 1 para `rain_1h`, vento, umidade, pressão)**

- Endpoint: `https://api.open-meteo.com/v1/forecast`
- Sem chave de API, sem cadastro · Limite gratuito: 10.000 chamadas/dia · Limite interno: 9.500/dia
- `hourly=precipitation`, `past_days=3`, `forecast_days=1`
- Cache: TTL 24h se a célula está seca, 3h se o MERGE mostra chuva ativa
- Modo de desenvolvimento: `WEATHER_CACHE_ONLY=true`

**Histórico de posição na arquitetura**: substituiu a OpenWeatherMap (o plano gratuito da OpenWeatherMap não tinha endpoint de histórico — `rain_72h` vinha de previsão futura, não de chuva observada). Foi rebaixada pra camada 2 numa tentativa de migrar pra WeatherAPI.com, e voltou a ser camada 1 no mesmo dia — a cota real (10.000/dia) é maior que o plano gratuito da WeatherAPI (3.333/dia), e um plano Business com cota maior foi contratado por um período (ver Roadmap sobre renovação).

## WeatherAPI.com — fallback de emergência

**Status: ATIVO (camada 2)**

- Endpoint: `https://api.weatherapi.com/v1/forecast.json` (não `current.json` — só o `forecast.json` devolve a série horária necessária)
- Precisa de `WEATHERAPI_KEY` configurada · Limite gratuito: ~3.333/dia (100K/mês) · Limite interno: 3.000/dia
- Plano Business contratado (333.333/dia por um período, ver [Roadmap](Roadmap) sobre renovação) não é solução durável por si só — por isso não virou fonte primária
- Usada só quando a Open-Meteo falha ou esgota a cota do dia
- Quando ativa, `rain_72h`/`rain_peak_3h` continuam vindo do MERGE (ou do cache) — a WeatherAPI não tem janela de 72h sem custo extra de chamadas

## CPTEC/INPE — maré

**Status: INATIVO** (serviço degradado do lado do órgão, confirmado múltiplas vezes)

- URL: `http://ondas.cptec.inpe.br/~rondas/mares/index.php?cod={codigo}&mes={MM}&ano={AA}` — só responde em HTTP puro, upgrade forçado pra HTTPS falha (`SSL routines:OPENSSL_internal:UNSUPPORTED_PROTOCOL`)
- **Status confirmado por inspeção direta do HTML**: não é mudança de layout quebrando o parser — a página retorna uma tabela genuinamente vazia (`<div class="tabua">` sem linhas) pra qualquer estação/mês/ano testado, incluindo meses passados. O catálogo de estações (dropdown "Selecione outro local") continua respondendo normalmente — 44 estações no Brasil inteiro, todas já mapeadas em `cities.tide_code` (ver abaixo) desde a expansão pra Centro-Oeste/Norte, que adicionou os 6 códigos de PA/AP restantes (Ilha da Trindade não tem município habitado associado, fica fora por natureza).
- Investigado como alternativa: o webservice estruturado da Marinha foi descontinuado em 2018. A fonte real hoje é um PDF anual por estação (`marinha.mil.br/chm/.../tabua_{ano}_0.pdf`), tecnicamente parseável via `pdfplumber` (testado com um exemplo de anos anteriores) — mas as páginas de listagem necessárias pra descobrir a URL de cada estação no ano corrente retornam 403 (WAF).
- **Decisão**: formalizar o fallback neutro (0,5) em vez de investir agora na integração com o PDF.
- Cache: mensal no Supabase (1 entrada por cidade por mês, quando havia dado).
- 312 municípios costeiros no total; 115 deles têm `tide_code` cadastrado (~37%).
- Municípios a mais de 80km de qualquer estação ficam sem `tide_code` — decisão deliberada, distinta da falta de dado por fonte fora do ar.

Impacto no modelo: a variável de maré (peso 8%) fica sempre em 0,5. A regra automática 2 (maré alta + chuva costeira) nunca dispara enquanto o CPTEC estiver inativo.

## WorldTides — maré (fallback preparado, pendente de chave)

**Status: PENDENTE** (estrutura pronta, aguardando `WORLDTIDES_API_KEY`)

Nota: as VAPID keys — usadas pelas notificações push (`web-push`, ver [Features](Features) e [Stack](Stack)), não pela WorldTides — já foram configuradas na Vercel: `NEXT_PUBLIC_VAPID_PUBLIC_KEY` ✅, `VAPID_PRIVATE_KEY` ✅, `VAPID_EMAIL` ✅. Falta só a chave da WorldTides em si (`WORLDTIDES_API_KEY`), que depende de criar conta em worldtides.info (~$5/mês) — as duas integrações são independentes uma da outra.

Pesquisadas 7 fontes alternativas pro CPTEC (FEMAR, DHN/Marinha via acesso alternativo, Copernicus Marine Service, HYCOM, OSU TPXO, NOAA — só EUA, descartada de saída — e WorldTides). WorldTides venceu: cobre o Brasil inteiro por interpolação harmônica (não depende de uma lista fixa de estações, ao contrário do CPTEC), tem API REST documentada e self-service, e o custo real é baixo — maré é previsão astronômica, não precisa refresh diário, então as ~22 cidades costeiras do projeto consomem só ~44-88 créditos/**semana**, dentro do plano mais barato (~$4,99/mês, 20.000 créditos). Copernicus e HYCOM foram descartados apesar de boa cobertura/cadência — os dois filtram ou não modelam o sinal de maré em si (servem pra mesoescala/correntes, não maré). DHN/Marinha (a fonte original) segue confirmadamente fora do ar.

- Endpoint: `https://www.worldtides.info/api/v3`, autenticação via query param `key`
- `heights=` (série de altura em metros) + `datums=` (referências MLLW/MHHW pra normalizar a altura numa escala 0-1 comparável entre portos) — 1 crédito cada por chamada de 7 dias
- Localização por `lat`/`lon` direto, sem precisar de um código de estação fixo
- **O que já existe no código**: `lib/worldtides.ts` (interfaces + `normalizeTideHeight()` + stub de `getCurrentTideLevel()` que lança erro até a chave existir) e `getTideLevel()` em `lib/cptec.ts` (ordem de fallback CPTEC → WorldTides → neutro). **Nenhum cron usa isso ainda** — só passa a valer quando alguém trocar as chamadas de `getCurrentTideLevel`/`getTideLevelCacheOnly` nos crons por `getTideLevel()`, depois que a chave estiver configurada e a chamada real implementada.

## ANA / BHO — hidrografia nacional

**Status: ATIVO**

- Geopackage nacional: `geoft_bho_curso_dagua.gpkg` (2,7GB, Brasil inteiro, 2.751.685 feições)
- `process_bho.py` usa **STRtree** (índice espacial do shapely) em vez de `unary_union` + loop — a abordagem antiga não terminava em tempo viável pra Sul/Sudeste
- Bbox usado no `read_file` (pushdown, evita carregar o Brasil inteiro em memória) — histórico:
  - Original: `(-45,0, -15,0, -35,0, -1,0)` — cortava oeste do MA, sul da BA, litoral leste de João Pessoa, Fernando de Noronha
  - Ampliado pro Nordeste inteiro: `(-49,5, -19,0, -31,5, -1,5)`
  - A Bahia nunca tinha sido reprocessada com esse bbox ampliado (só MA/PB/PI/PE foram) — corrigido depois, hydro_proximity=0 na Bahia caiu de 102 pra 12 bairros (os 12 restantes são interior semiárido, sem corpo d'água mapeado nas proximidades — valor correto, não bug)

## IBGE — setores censitários 2022

**Status: ATIVO**

- FTP: `https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_de_setores_censitarios__divisoes_intramunicipais/censo_2022/setores/shp/{UF}/`
- Campos: `NM_MUN`, `NM_BAIRRO`, `NM_DIST`, `NM_SUBDIST`
- Fallback de nome: `NM_BAIRRO` → `NM_SUBDIST` → `NM_DIST`
- Limitação: municípios pequenos não têm `NM_BAIRRO` — afeta ~46% dos registros nacionais, incluindo São Paulo, Campinas e Sorocaba especificamente (confirmado também no GeoSampa — nem o portal da própria Prefeitura de SP tem bairro pra consulta programática)
- Codificação mista UTF-8/Latin-1 entre estados — tratada no pipeline

## NASA SRTM — altimetria

**Status: ATIVO (dado estático, não atualizado)**

- Via OpenTopography API: `https://portal.opentopography.org/API/globaldem`
- Resolução: ~30m (SRTMGL1) · Cota: 50 chamadas/dia (plano gratuito) — esgotada durante a expansão nacional, contornada processando em quadrantes/lotes ao longo de vários dias
- Usado pra `terrain_slope` por bairro (declividade média dentro do polígono)

## Hidrografias locais

O que foi de fato **integrado** ao cálculo de `hydro_proximity` (combinado via `max()` com a BHO nacional, nunca substituindo), versus só identificado:

| Fonte | Órgão | Status |
|---|---|---|
| Recife | Prefeitura do Recife (faixas marginais de recursos hídricos) | ✅ Integrada — `process_hydro_recife.py`, prioriza dado local, completa com BHO numa vizinhança de ~11km |
| Sergipe (71 municípios, não só Aracaju) | SERhidro/SEMAC | ✅ Integrada — `process_hydro_sergipe.py` |
| Paraíba | AESA (Drenagem Principal + Rios da Paraíba) | ⛔ **Não integrada** — baixada, mas nunca gerou `UPDATE` em `hydro_proximity` (PB já tinha 100% de cobertura via BHO nacional; o cruzamento com a base local ficou como melhoria de precisão futura, nunca concluído) |
| Ceará | IPECE/IDE-CE | ⛔ **Não integrada** — geoportal inacessível durante toda a tentativa, nunca chegou a ser baixada |

## Bairros municipais (geometria oficial, não setor censitário)

- **Aracaju (SE)**: MapAju/SIUGWEB — obtido, geoportal oficial ativo, exportação direta.
- **Teresina (PI) e João Pessoa (PB)**: tentados, bloqueados por WAF/JS nos respectivos portais municipais — os bairros reais dessas 2 cidades no banco vêm do Censo 2022 padrão, não de um shapefile municipal dedicado.
- **São Luís (MA)**: GISMaps, baixado com limitação de acesso comercial — não integrado (município ficou só com 1 polígono de fallback no nível municipal).

## Estações de maré CPTEC cadastradas em `cities.tide_code`

44 estações distintas, atribuídas a 115 municípios (312 municípios costeiros no total — a maioria fica sem estação a menos de 80km e permanece deliberadamente sem `tide_code`). Metodologia de atribuição por proximidade: alta confiança (≤30km) direta; média confiança (30-80km) documentada; baixa confiança (>80km) não atribuída.

| Código | Estação | Estados atendidos (proximidade) |
|---|---|---|
| 40140 | Porto de Salvador | BA (Salvador) |
| 40145 | Porto de Ilhéus | BA (Ilhéus) |
| 40135 | Porto de Aratu | BA (Candeias) |
| 40118 | Porto de Madre de Deus | BA (Madre de Deus) |
| 30645 | Porto de Recife | PE (Recife, Olinda, Jaboatão, Igarassu, Itapissuma, Ilha de Itamaracá, Goiana) |
| 30685 | Porto de Suape | PE (Cabo de Santo Agostinho, Ipojuca, Barreiros, Sirinhaém, Rio Formoso, Tamandaré, São José da Coroa Grande), AL (Japaratinga, Maragogi) |
| 30955 | Fernando de Noronha | PE (Fernando de Noronha) |
| 30461 | Porto de Natal | RN (Natal) |
| 30407 | Porto de Areia Branca-Termisa | RN (Areia Branca), CE (Icapuí) |
| 30443 | Porto de Guamaré | RN (Guamaré) |
| 30445 | Porto de Macau | RN (Macau) |
| 30340 | Porto de Mucuripe | CE (Fortaleza, Caucaia, Aquiraz, Cascavel, Eusébio) |
| 30337 | Terminal Portuário de Pecém | CE (São Gonçalo do Amarante, Paracuru, Paraipaba, Itapipoca, Trairi) |
| 30540 | Porto de Cabedelo | PB (Cabedelo, João Pessoa, Conde, Lucena, Marcação, Mataraca, Baía da Traição, Pitimbu, Rio Tinto, Santa Rita) |
| 30725 | Porto de Maceió | AL (Maceió, Barra de Santo Antônio, Barra de São Miguel, Coruripe, Jequiá da Praia, Marechal Deodoro, Paripueira, Passo de Camaragibe, Porto Calvo, Porto de Pedras, Roteiro, São Miguel dos Milagres) |
| 30825 | Capitania dos Portos de Sergipe | SE (Aracaju, Estância, Indiaroba, Itaporanga d'Ajuda) |
| 30810 | Terminal Marítimo Inácio Barbosa | SE (Barra dos Coqueiros, Brejo Grande, Pacatuba, Pirambu, Santo Amaro das Brotas) |
| 30120 | São Luís | MA (São Luís, Alcântara, Axixá, Bacabeira, Bacurituba, Bequimão, Cajapió, Cedral, Guimarães, Icatu, Paço do Lumiar, Raposa, Rosário, São José de Ribamar) |
| 30140 | Porto de Tutóia | MA (Tutóia, Araioses, Barreirinhas, Paulino Neves) |
| 30225 | Porto de Luís Correia | PI (Luís Correia, Cajueiro da Praia, Ilha Grande, Parnaíba), CE (Barroquinha) |
| 60132 | Porto de Paranaguá | PR (Paranaguá) |
| 60139 | Terminal Portuário da Ponta do Félix | PR (Antonina) |
| 50170 | Porto de Angra dos Reis | RJ (Angra dos Reis) |
| 50156 | Porto do Forno | RJ (Arraial do Cabo) |
| 50145 | Porto de Itaguaí | RJ (Itaguaí) |
| 50116 | Terminal Marítimo de Imbetiba | RJ (Macaé) |
| 50165 | Terminal da Ilha Guaíba | RJ (Mangaratiba) |
| 50140 | Porto do Rio de Janeiro | RJ (Rio de Janeiro) |
| 60370 | Porto do Rio Grande | RS (Rio Grande) |
| 60245 | Porto de Florianópolis | SC (Florianópolis) |
| 60250 | Porto de Imbituba | SC (Imbituba) |
| 60235 | Porto de Itajaí | SC (Itajaí) |
| 60220 | Porto de São Francisco do Sul | SC (São Francisco do Sul) |
| 50225 | Porto de Santos | SP (Santos) |
| 50210 | Porto de São Sebastião | SP (São Sebastião) |
| 40280 | Terminal da Ponta do Ubu | ES (Anchieta) |
| 40240 | Terminal de Barra do Riacho | ES (Aracruz) |
| 40252 | Porto de Vitória | ES (Vitória) |
| 10520 | Porto de Belém | PA (Belém) |
| 10566 | Porto de Vila do Conde | PA (Barcarena — distrito industrial de Barcarena) |
| 10572 | Trapiche de Breves | PA (Breves, Marajó) |
| 20520 | Fundeadouro de Salinópolis | PA (Salinópolis) |
| 20535 | Ilha dos Guarás | PA (Curuçá — pesquisado: a ilha pertence a Curuçá, não é município próprio) |
| 10615 | Porto de Santana-Icomi | AP (Santana) |

Nota de correção: a chave que atribui `tide_code` por nome de município (`TIDE_CODE_OVERRIDES` em `upload_state_expansion.js`) era indexada só por nome, sem UF — causou uma colisão real (Candeias-MG, interior, recebeu por engano o código do Porto de Aratu-BA). Corrigido tanto o dado quanto a chave (agora `"Nome::UF"`).

Nota sobre Porto de Santana-Icomi: o próprio catálogo do CPTEC rotula essa estação como "-AM" (Amazonas), mas geograficamente é Amapá — pesquisado e confirmado: ICOMI (Indústria e Comércio de Minérios) operou a mina de manganês de Serra do Navio/AP e escoava pelo Porto de Santana, no município de Santana-AP. Duas estações do catálogo ficaram sem atribuição por ambiguidade: Ilha do Mosqueiro (10525, é distrito da própria Belém, já coberto por 10520) e "Barra Norte do Rio Amazonas-Ponta do Céu" (10653, baliza de navegação em alto-mar na foz do Amazonas, candidatos ambíguos demais entre Oiapoque/Chaves/Afuá pra atribuir com confiança).

## Investigadas e descartadas

- **BRAMS/CPTEC**: ciclo de publicação de 1x/dia, regressão frente à Open-Meteo/MERGE.
- **INMET (API horária)**: exige token de acesso, processo burocrático não resolvido nesta fase. Já é usado indiretamente (eventos históricos em `historical_events`, e o próprio MERGE incorpora pluviômetros do INMET).
- **NASA GPM IMERG direto**: substituído pelo MERGE, que já entrega o mesmo tipo de dado combinado com satélite + pluviômetro com menos fricção de acesso (sem conta NASA Earthdata).
