# COVERAGE — BC legado (Mekano-API)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (glob/grep) nesta rodada; sem grafo de código.

## Rodada 2026-12-17 (full, staged) — Mekano-API @ 96d66e5

| Fatia | Definição da contagem | Detectado | Coberto | Data | Hash |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 2. Modelo | tabelas mapeadas / tabelas em migrations (V1–V40, 37 arquivos) | 18 | 18 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 2. Modelo | views mapeadas / views em migrations | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 2. Modelo | entidades JPA mapeadas / classes `*Entity` (sem BaseEntity) | 16 | 16 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 3. Endpoints | endpoints mapeados / anotações @GET/@POST/@PUT/@PATCH/@DELETE em mekano-rest | 62 | 62 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 3. Telas FE | telas mapeadas / rotas de FE no repo | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 4. Eventos | tipos de evento mapeados / classes em domain/event | 15 | 15 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 4. Observers/listeners | métodos @Observes mapeados / @Observes em src/main | 10 | 10 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 5. Drift API×FE | divergências API×FE / FE no repo (não aplicável) | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — triggers | triggers mapeados / detectados (CREATE TRIGGER) | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — SPs/funções | SPs/funções mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — CHECK | CHECKs mapeados / detectados | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — views com lógica | views mapeadas / detectadas | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. Jobs agendados | jobs mapeados / detectados (@Scheduled) | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. Tabelas de configuração | tabelas de config mapeadas / detectadas por nome | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. Proxy imperativo | métodos públicos de escrita com ≥1 candidata / total listado (estimativa por inspeção) | 46 | 30/46 | 2026-12-17 | Mekano-API @ 96d66e5 |
| Infra | arquivos de infra lidos (total ou parcial) / arquivos de infra versionados (terraform 14, k8s 11, workflows 2) | 27 | 11 | 2026-12-17 | Mekano-API @ 96d66e5 |
| Rodada — densidade | traceability_density: âncoras [arquivo:linha] verificadas na fila ÷ candidatas (65) | 184 âncoras | 2,83 | 2026-12-17 | Mekano-API @ 96d66e5 |
| Rodada — força | distribuição confirmed / inferred / gap | 65 | 63 / 2 / 0 | 2026-12-17 | Mekano-API @ 96d66e5 |

Fora da cobertura declarada: arquivos k8s `alloy.yaml`, `evolution*.yaml`, `secret.yaml`, `namespace.yaml`; `docker-compose*.yml`; `infra_metrics_monitoring/**`; testes (`src/test`, 96 arquivos); `docs/**` e `.planning/**` (documentação, não fonte de regra). Fase 3 (Lambda de autenticação CPF, Mekano-Infrastructure-K8s, Mekano-Infrastructure-Database) fora de escopo (charter §9).
