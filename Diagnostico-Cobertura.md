# Diagnóstico de Cobertura (2026-07-19)

Levantamento read-only da cobertura de bairros/dados do Nordeste inteiro, feito
direto no Supabase de produção. Relatório completo com todas as tabelas e
queries: [`diagnostico_cobertura.md`](https://github.com/luarawork/chuvarada/blob/main/diagnostico_cobertura.md)
no repositório (CSV por cidade em `scripts/diagnostico_panorama_cidades.csv`).

## Números gerais

- **1.794/1.794 municípios** do Nordeste cadastrados (100%, conferido contra a API do IBGE).
- **7.116 bairros/distritos**, em **1.793 municípios** (só 1 sem bairro nenhum).
- **100% dos bairros** têm score de risco calculado.
- **99,89%** têm `terrain_slope` real (só 8 bairros com placeholder remanescente).
- **94,6%** têm `hydro_proximity` computado — a maior parte do resto tem causa raiz identificada (ver abaixo), não é dado realmente ausente por limitação de fonte.

## Achados principais

1. **São Luís (MA) é a única cidade sem bairro nenhum.** Causa: o bairro dela já
   foi processado com sucesso (está em `neighborhoods_state_ma.geojson`, com
   `hydro_proximity`/`terrain_slope` reais), mas o script de upload pulou por já
   existir uma linha em `cities` — sem checar se essa linha tinha bairro de
   verdade associado. Dado pronto pra reaproveitar, só falta o INSERT.

2. **`hydro_proximity=0` em ~230 bairros de MA/BA/PB/PI não é "longe d'água"** —
   é o bounding box nacional usado em `process_bho.py` (`NORDESTE_BBOX`)
   cortando o oeste do Maranhão e o sul da Bahia antes mesmo de calcular
   distância. Corrigível alargando o bbox e reprocessando.

3. **Colisão de nome**: `Areia Branca` existe em dois estados (RN, costeira, e
   SE, não-costeira) e ambas acabaram com o mesmo `tide_code` "30407", porque
   o mapa de códigos de maré é indexado só pelo nome do município, sem UF.

4. **151 de 170 municípios costeiros não têm `tide_code` cadastrado** — maré
   não entra no score desses (8% do peso do modelo fica de fora).

5. **Granularidade distrito vs. bairro**: no interior, boa parte dos "bairros"
   no banco são na verdade o distrito administrativo inteiro (às vezes o
   município inteiro), porque o Censo 2022 do IBGE não nomeia bairro pra
   município pequeno. Na Bahia isso chega a ~65% dos registros. Limitação
   estrutural da fonte, não bug de pipeline — mas vale deixar visível no app.

## O que ainda não foi corrigido

Este diagnóstico é só leitura — nenhuma das correções acima foi aplicada no
banco ainda. Ver a seção "Recomendações" do relatório completo pra prioridade
sugerida (o item 1, São Luís, é o de maior impacto com menor esforço).
