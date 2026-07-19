# Modelagem do Banco de Dados

Todas as tabelas vivem no Postgres do Supabase, com RLS habilitado em todas elas.

## Diagrama ER (texto)

```
cities 1───* neighborhoods 1───* risk_scores
                              1───* risk_events
                              1───* user_favorites
                              1───* notifications
cities 1───* tide_cache
cities 1───* weather_cache
auth.users 1───* user_favorites
auth.users 1───* notifications
```

## Tabelas

### cities
| campo | tipo | descrição |
|---|---|---|
| id | uuid | PK |
| name | text | nome da cidade |
| state | text | UF |
| lat, lng | float | coordenadas do centro da cidade |
| tide_code | text | código CPTEC da tábua de maré (null se não aplicável) |
| data_level | text | `full` / `partial` / `minimal` |
| active | boolean | se a cidade está sendo processada pelo cron |

### neighborhoods
| campo | tipo | descrição |
|---|---|---|
| id | uuid | PK |
| city_id | uuid | FK → cities |
| name | text | nome do bairro |
| geometry | jsonb | polígono GeoJSON |
| terrain_slope | float | declividade normalizada (0 = plano, 1 = íngreme) |
| hydro_proximity | float | proximidade de corpo d'água (0 = longe, 1 = muito próximo) |
| is_coastal | boolean | dentro de 2km da costa |

### risk_scores
Série temporal com o score calculado a cada rodada do cron (20min). Guarda o
score final, o nível (`normal`/`attention`/`critical`) e todas as variáveis
brutas usadas no cálculo, para permitir auditoria e o gráfico de histórico.
Índice em `(neighborhood_id, calculated_at desc)` para consultas rápidas de
histórico por bairro.

### risk_events
Um registro por "episódio" de risco crítico em um bairro — abre quando o nível
vira `critical` e fecha (`ended_at`) quando volta a cair. Usado para linha do
tempo de eventos notáveis, não para o histórico de score bruto.

### tide_cache
Cache mensal da tábua de maré do CPTEC (`data` guarda o objeto completo com
dias/horários/alturas + `max_level`/`min_level` do mês). Evita bater no CPTEC
a cada request.

### weather_cache
Última leitura do OpenWeatherMap por cidade, renovada a cada 20 minutos.

### user_favorites / notifications
Estrutura pronta para quando o fluxo de autenticação/UI for implementado.
RLS restringe cada usuário aos próprios registros (`auth.uid() = user_id`).

## RLS Policies

Todas as tabelas de dados públicos (`cities`, `neighborhoods`, `risk_scores`,
`risk_events`, `tide_cache`, `weather_cache`) têm policy de leitura pública
(`for select using (true)`) — qualquer cidadão pode consultar sem login.

`user_favorites` e `notifications` são restritas ao próprio usuário via
`auth.uid() = user_id`.

## Correções de dados (2026-07-19)

Três correções pontuais aplicadas após o [Diagnóstico de Cobertura](Diagnostico-Cobertura):

- **São Luís (MA)** não tinha nenhuma linha em `neighborhoods` — o bairro já
  estava processado (geometria + `terrain_slope`/`hydro_proximity` reais),
  só não tinha sido inserido por um bug de skip no script de upload. Inserido
  manualmente (`scripts/fix_sao_luis_neighborhood.js`); São Luís agora tem 1
  bairro com score de risco calculado normalmente pelo cron.
- **`tide_code` duplicado** entre Areia Branca/RN (costeira) e Areia
  Branca/SE (interior) — corrigido, SE ficou com `tide_code = null`
  (`scripts/fix_areia_branca_tide_code.js`).
- **8 bairros com `terrain_slope` placeholder (0,5)** — todos recalculados a
  partir de SRTM real (2 com raster já disponível, 6 com recorte adicional
  baixado via OpenTopography). 0 bairros com placeholder restante no banco.

## Retenção do histórico

Para não deixar `risk_scores` crescer indefinidamente:

- **Últimas 24h**: granularidade total (um registro a cada 20min).
- **24h a 2 semanas**: agregado para 1 registro por hora.
- **Além de 2 semanas**: agregado para 1 registro por dia.

Implementado via `pg_cron` (`scripts/sql/004_retention.sql`), rodando
diariamente às 3h.
