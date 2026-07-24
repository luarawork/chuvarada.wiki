# Architecture

Como as peças do Chuvarada se encaixam. Pra tecnologias específicas ver [Stack](Stack), pra schema ver [Database](Database), pra endpoints ver [APIs](APIs).

## Visão geral

```mermaid
flowchart TB
    subgraph Client["Cliente (navegador/PWA)"]
        Map["Mapa Leaflet<br/>(heatmap/município/bairro)"]
        Panel["Painel de detalhe<br/>+ favoritos + relatos"]
    end

    subgraph App["Next.js (App Router)"]
        API["Rotas app/api/*"]
        Pool["Pool pg direto<br/>(bypassa RLS)"]
    end

    subgraph DB["Supabase (Postgres)"]
        Tables["cities, neighborhoods,<br/>risk_scores, weather_cache,<br/>merge_cache, user_reports..."]
        Realtime["Realtime<br/>(postgres_changes)"]
        Locks["system_locks"]
    end

    subgraph Cron["GitHub Actions"]
        MergeJob["update_merge<br/>(hourly)"]
        ScoresJob["update_scores<br/>(hourly, needs: update_merge)"]
        WeatherJob["update_weather<br/>(30min, desacoplado)"]
        ArchiveJob["archive<br/>(diário)"]
    end

    subgraph External["Fontes externas"]
        MergeSrc["MERGE/CPTEC"]
        OpenMeteo["Open-Meteo"]
        WeatherAPI["WeatherAPI.com"]
        TideSrc["CPTEC maré (inativo)"]
        B2["Backblaze B2"]
    end

    Map -- "GET /api/neighborhoods, /api/municipalities" --> API
    Panel -- "GET /api/score, /api/forecast, /api/history" --> API
    Panel -- "POST /api/reports, /api/suggestions" --> API
    API -- leitura pública --> Tables
    API --> Pool --> Tables
    Tables -- muda --> Realtime -- push --> Map

    MergeJob --> MergeSrc
    MergeJob -- grava --> Tables
    ScoresJob -- lê cache, calcula score --> Tables
    WeatherJob --> OpenMeteo
    WeatherJob -.fallback.-> WeatherAPI
    WeatherJob -- grava --> Tables
    ArchiveJob -- move risco >48h --> B2
    API -- lê histórico antigo --> B2

    MergeJob -. lock merge_cache_write .- Locks
    ScoresJob -. lock cron_running .- Locks
```

## Camadas de acesso ao banco

Duas formas distintas de falar com o Supabase, escolhidas por caso de uso:

- **`supabase-js` (client REST, respeita RLS)** — leituras públicas simples do navegador: mapa, busca de cidade, listagem de relatos ativos.
- **Pool `pg` direto (`lib/db.ts`, bypassa RLS)** — tudo que precisa de escrita em lote ou lógica que não deveria ficar exposta via REST: os 2 cronos, upload de bairros/municípios, e as rotas de relato/sugestão (que fazem sua própria validação de dono/rate-limit em vez de depender só de RLS). Não há `SUPABASE_SERVICE_ROLE_KEY` configurada — o pool usa a connection string direta do Postgres.

## Fluxo do cron (3 GitHub Actions)

O cron de risco foi dividido em 2 partes independentes depois que rodar busca de clima + cálculo de score no mesmo ciclo causou rate-limit em cascata no Open-Meteo sempre que o cache expirava nacionalmente de uma vez:

1. **`merge-and-scores-update.yml`** (a cada hora) — 2 jobs sequenciais via `needs`:
   - `update_merge`: roda `scripts/fetch_merge_cptec.py`, grava chuva acumulada/pico em `merge_cache`.
   - `update_scores`: só começa depois que `update_merge` termina — chama `GET /api/cron/scores`, que recalcula `risk_scores` pra todos os bairros a partir do `weather_cache`/`merge_cache` já existentes, **sem chamar nenhuma API de clima**. A ordem via `needs` (não offset de horário) evita a race condition de ler `merge_cache` parcialmente atualizado no meio da escrita.
2. **`weather-update.yml`** (a cada 30min) — chama `GET /api/cron/weather`, que atualiza `weather_cache` aos poucos, em lotes pequenos, desacoplado do cron de scores de propósito.
3. **`archive-history.yml`** (diário) — move `risk_scores` com mais de 48h pro Backblaze B2 (`scripts/archive_to_b2.ts`), comprimido e particionado por data/estado.

Ver [Stack](Stack) e `scripts/SETUP_ACTIONS.md` pra configuração; `GET /api/cron/update` (cron único original, um só ciclo fazendo tudo) existe ainda no código como fallback manual depreciado, não faz parte do fluxo de produção.

### Proteção contra execução concorrente

`system_locks` (tabela simples de lock por chave + timestamp) evita 2 problemas distintos:

- `merge_cache_write` (máx. 30min): protege a escrita do `fetch_merge_cptec.py` — se o cron de scores rodasse no meio dessa escrita, leria célula parcialmente atualizada.
- `cron_running` (máx. 15min): evita 2 disparos simultâneos do cron de scores (ex: disparo manual de teste enquanto o agendado já está no meio do ciclo).

## Camadas de fallback de clima

`getBestRainData()` decide a fonte de `rain_72h`/`rain_peak_3h`: usa o maior valor entre MERGE e Open-Meteo quando ambos disponíveis (um evento convectivo muito localizado pode escapar da grade de ~10km do MERGE), ou só Open-Meteo se o MERGE estiver indisponível/desatualizado (>6h). Pra `rain_1h`/vento/umidade/pressão, a cadeia é: Open-Meteo (camada 1) → WeatherAPI.com (camada 2, só quando a cota da Open-Meteo esgota) → cache existente → valores neutros. Ver [Score Model](Score-Model) e [APIs](APIs) pro detalhe de cada fonte.

## Maré

Endpoint próprio (`/api/tide`) e cache mensal (`tide_cache`), mas a fonte (CPTEC/INPE) está inativa — todo bairro costeiro recebe `tide_level = 0,5` (neutro) até uma fonte alternativa ser integrada. Ver [Roadmap](Roadmap).

## Carregamento do mapa por viewport

Nem bairros nem municípios carregam a base inteira de uma vez — o cliente busca por bounding box do mapa visível (`/api/neighborhoods`, `/api/municipalities`), com debounce de 300ms nos eventos de mover/dar zoom do Leaflet. Municípios (poucos, ~5.570) são buscados uma única vez com um bbox nacional fixo em vez de refazer a cada movimento — bairros (28.483, pesados demais pra carregar de uma vez) continuam sob demanda por viewport.

## Segurança e rate limiting

Ver [Security](Security) pro modelo de segurança completo (RLS, autenticação de cron, rate limiting por IP em endpoints públicos, headers de segurança).
