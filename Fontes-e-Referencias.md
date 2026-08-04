# Fontes e Referências

Esta página documenta as fontes utilizadas para embasar decisões do modelo de risco, validações contra eventos reais, e contexto climático do projeto.

---

## Contexto climático — El Niño 2026

Fontes que embasam o contexto de urgência do projeto:

| Fonte | Instituição | O que documenta | Link |
|---|---|---|---|
| El Niño 2026: detalhes sobre os possíveis impactos no Brasil | Poder360 | Chuvas acima da média no Sul jul-set/2026; probabilidade >90% de permanência até 2027 | [poder360.com.br](https://www.poder360.com.br/poder-sustentavel/el-nino-2026-detalhes-sobre-os-possiveis-impactos-no-brasil/) |
| Super El Niño 2026: o que esperar | Greenpeace Brasil | RS, SC e PR concentram maiores riscos de enchentes; impactos mais severos em comunidades periféricas | [greenpeace.org/brasil](https://www.greenpeace.org/brasil/blog/super-el-nino-2026/) |
| El Niño em 2026? | INMET | Probabilidade >80% de formação a partir de agosto; efeitos opostos Norte vs Sul | [portal.inmet.gov.br](https://portal.inmet.gov.br/noticias/el-ni%C3%B1o-em-2026) |
| El Niño 2026: monitoramento, previsões e impactos | INMET | Boletim oficial conjunto INPE/INMET/Funceme/CENSIPAM | [portal.inmet.gov.br](https://portal.inmet.gov.br/noticias/el-ni%C3%B1o-2026-saiba-detalhes-sobre-o-monitoramento-previs%C3%B5es-e-os-poss%C3%ADveis-impactos-do-fen%C3%B4meno-no-brasil) |
| Nota Técnica El Niño 2026 | INPE/INMET/Funceme/CENSIPAM | Documento técnico completo com projeções regionais | [gov.br/inpe (PDF)](https://www.gov.br/inpe/pt-br/assuntos/ultimas-noticias/NotaTecnicaConjuntaElNino2026_INPEINMETFuncemeCENSIPAM.pdf) |
| El Niño confirmado: o que o RS pode esperar | Brasil de Fato | El Niño 2026/2027 pode ser o mais intenso em 140 anos; NOAA confirmou em junho | [brasildefato.com.br](https://www.brasildefato.com.br/2026/06/19/el-nino-confirmado-o-que-o-rio-grande-do-sul-pode-esperar-com-a-volta-do-fenomeno/) |
| Super El Niño: efeitos no Brasil | CNN Brasil | Segundo semestre de 2026 pode ter Super El Niño; impactos até 2027 | [cnnbrasil.com.br](https://www.cnnbrasil.com.br/ciencia/super-el-nino-quais-efeitos-podem-ser-provocados-no-brasil/) |

---

## Validações do modelo contra eventos reais

Eventos de alagamento reais que foram cruzados com os scores calculados pelo Chuvarada:

| Data | Cidade | Estado | O que aconteceu | Score do modelo | Resultado | Fonte |
|---|---|---|---|---|---|---|
| jul/2026 | Natal | RN | 17 pontos de alagamento confirmados pela STTU; bairros afetados: Ribeira, Alecrim, Tirol, Petrópolis, NSN, Candelária, Pajuçara, Neópolis, Cidade da Esperança, Quintas, Planalto, Ponta Negra, Areia Preta | rain_72h=127-147mm via MERGE | 13/13 bairros noticiados em crítico ✅ | [agorarn.com.br](https://agorarn.com.br/natal/sttu-17-pontos-alagamento-em-natal/) |
| jul/2026 | Natal | RN | Comerciantes relatam prejuízos por alagamento em Moema | Crítico | Confirmado ✅ | [agorarn.com.br](https://agorarn.com.br/natal/comerciante-prejuizos-alagamento-moema/) |
| jul/2026 | Natal | RN | 17 pontos intransitáveis após chuvas | Crítico | Confirmado ✅ | [g1.globo.com](https://g1.globo.com/rn/rio-grande-do-norte/noticia/2026/07/21/ruas-e-avenidas-ficam-alagadas-em-natal-apos-chuvas-confira-pontos-intransitaveis.ghtml) |
| jul/2026 | Natal | RN | 17 pontos de alagamento e semáforos quebrados | Crítico | Confirmado ✅ | [grandeponto.com.br](https://grandeponto.com.br/noticia/chuvas-deixam-17-pontos-de-alagamento-e-semaforos-quebrados-em-natal-confira) |
| jul/2026 | Municípios do Piauí | PI | Municípios registram chuvas acima de 100mm | Monitorado | Registrado ⚠️ | [cidadeverde.com](https://cidadeverde.com/cidades/459359/municipios-do-piaui-registram-chuvas-acima-de-100mm-orgaos-monitoram-alagamento) |
| jul/2026 | Rio Grande do Sul | RS | Frente fria com chuva uniforme — ~95% dos bairros gaúchos em atenção/crítico | Atenção/Crítico (padrão frontal) | Consistente ✅ | — |
| jul/2026 | Santa Maria | RS | Rio Vacacaí-Mirim transbordou de verdade, evacuação de bairros (João Goulart, Km 3, Campestre do Menino Deus), alerta vermelho INMET (>100mm) | `rain_72h≈96,75mm` (score em atenção, nunca chegou a crítico) | ❌ Subestimou | `docs/reports/validacao_nacional.md` |

### Validação nacional contra eventos reais

Validação qualitativa (amostral, não estatística — ver limitação sobre granularidade de `historical_events` abaixo) cruzando o histórico do modelo com notícias reais de alagamento em vários estados: **89% de acerto (8 de 9 casos)** na amostra verificada individualmente. O único caso de subestimação confirmado foi Santa Maria/RS (linha acima) — `rain_72h` ficou ~3mm abaixo do limiar de 100mm da Regra 3, apesar do transbordamento real, sugerindo que esse limiar pode estar um pouco alto especificamente pra bacias urbanas pequenas do Sul. Relatório completo: `docs/reports/validacao_nacional.md`.

### MERGE estagnado — Naviraí e Itaquiraí (MS)

Caso real que motivou a salvaguarda de `last_changed_at` (ver [Score Model](Score-Model) e [Architecture](Architecture)): `rain_72h` ficou travado em ~120mm por 45+ horas depois que a chuva real (~101mm) já tinha passado, mantendo os dois municípios em crítico bem depois do evento ter acabado. `fetched_at` sozinho não detectava isso porque também avança quando só `is_near_neighborhood` muda, sem a chuva mudar de verdade.

### Evento investigado e resolvido — Natal, manhã sem alagamento visível apesar do mapa em atenção/crítico

**Observação original:** o mapa mostrava Natal majoritariamente em vermelho/amarelo (atenção/crítico) numa manhã em que relato presencial indicava a cidade sem alagamentos visíveis naquele momento.

**Causa raiz identificada:** a Regra 3 de crítico automático (`rain_72h > 100mm` **e** `rain_1h`) usava um limiar de `rain_1h > 0mm` — ruído de sensor/arredondamento (ex: 0,05mm) já bastava pra disparar crítico automático com o solo saturado, mesmo sem chuva de fato caindo naquele momento. Corrigido elevando o limiar pra `rain_1h > 1mm` (ver Regra 3 em [Score Model](Score-Model), coberto por teste de regressão em [Testing](Testing)).

**O que não era bug:** o comportamento remanescente depois da correção — score elevado por 1-2 dias após uma chuva forte real — é o funcionamento correto da janela móvel de 72h de `rain_72h`, não uma superestimação a corrigir.

---

## Fontes de dados do modelo

Documentação das fontes de dados usadas no modelo de risco:

| Fonte | Instituição | O que fornece | Documentação |
|---|---|---|---|
| MERGE/CPTEC | CPTEC/INPE | Precipitação: satélite GPM/IMERG + pluviômetros (~10km, ~3,5h latência) | [ftp.cptec.inpe.br](https://ftp.cptec.inpe.br/modelos/tempo/MERGE/GPM/) |
| BHO — Base Hidrográfica Ottocodificada | ANA | Rede hidrográfica nacional | [metadados.snirh.gov.br](https://metadados.snirh.gov.br) |
| Setores censitários 2022 | IBGE | Malha de bairros e distritos | [geoftp.ibge.gov.br](https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/) |
| SRTM — Altimetria | NASA via OpenTopography | Declividade do terreno (~30m resolução) | [portal.opentopography.org](https://portal.opentopography.org) |
| Open-Meteo | Open-Meteo | Vento, umidade, pressão, `rain_1h` | [open-meteo.com](https://open-meteo.com) |
| Tábua de marés | Marinha do Brasil via CPTEC | Nível de maré por estação | [ondas.cptec.inpe.br](http://ondas.cptec.inpe.br/~rondas/mares/) |
| Hidrografia municipal do Recife | Prefeitura do Recife | Faixas marginais dos recursos hídricos | [dados.recife.pe.gov.br](http://dados.recife.pe.gov.br) |
| Hidrografia de Sergipe | SERhidro/SEMAC | Rede hídrica estadual | [serhidro.semac.se.gov.br](https://serhidro.semac.se.gov.br) |
| Drenagem da Paraíba | AESA | Drenagem principal e rios da PB | [geoportal.aesa.pb.gov.br](https://geoportal.aesa.pb.gov.br) |

**Nota sobre a coluna `nuordemcda` da BHO**: a documentação pública da ANA (catálogo de metadados) nomeia o conceito de ordem hierárquica do trecho como `CDA_NU_ORDEM` — mas o GeoPackage `geoft_bho_curso_dagua.gpkg` exportado usa nomenclatura interna curta (`nuordemcda`, `nuareabacc` pra área de bacia), confirmada só inspecionando o arquivo real, não a documentação. Usada pra reprocessar `hydro_proximity` — ver [Score Model](Score-Model).

---

## Referências sobre modelagem hidrológica simplificada

Artigos e documentos que embasam a abordagem metodológica do modelo. Sem link próprio distinto — remetem aos mesmos portais já linkados na tabela de fontes de dados acima, não a um artigo/documento específico à parte:

| Título | Fonte | Relevância |
|---|---|---|
| Produto MERGE: fusão de precipitação por satélite e pluviômetros | CPTEC/INPE | Base do dado de precipitação usado no modelo |
| Base Hidrográfica Ottocodificada — Documentação técnica | ANA/SNIRH | Metodologia de codificação de bacias hidrográficas |
| SRTM Data — NASA Shuttle Radar Topography Mission | NASA | Base do dado de altimetria/declividade |

---

## Limitações conhecidas e documentadas

| Limitação | Impacto | Status |
|---|---|---|
| Sem dados de bueiros/galerias pluviais | Escoamento urbano não modelado diretamente | Estrutural — dado não existe publicamente |
| Pesos iguais para todos os tipos de chuva | Modelo pode sub ou superestimar no Sul (frontal) vs Nordeste (convectiva) | Melhoria futura — requer meteorologista |
| Tábua de marés CPTEC degradada | `tide_level` fixo em 0,5 para todos os bairros costeiros | Investigando alternativas |
| SP/Campinas/Sorocaba com distritos em vez de bairros | Granularidade menor nessas cidades | Limitação do Censo IBGE 2022 |
| Eventos sub-grade (<10km²) podem ser subestimados | Chuva muito localizada pode não aparecer no modelo | Mitigado pelos relatos de usuários |

Ver [Roadmap](Roadmap) e [Cobertura](Cobertura) para o detalhamento completo dessas e outras limitações.

---

## Como contribuir com novas fontes

Se você encontrou um evento de alagamento real que pode ser cruzado com os dados do Chuvarada, ou uma fonte de dados que pode melhorar o modelo, abra uma issue no repositório:

[github.com/luarawork/chuvarada/issues](https://github.com/luarawork/chuvarada/issues)
