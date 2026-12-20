# COVERAGE — BC OS-Service (Mekano-OS-Service-API)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (glob/grep/leitura); sem grafo de código.

## Rodada 2026-12-17 (full, staged) — Mekano-OS-Service-API @ b368afb

| Fatia | Definição da contagem | Detectado | Coberto | Data | Hash |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 2. Modelo | tabelas mapeadas / tabelas em migrations (V1 única) | 4 | 4 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 2. Modelo | entidades JPA mapeadas / classes *Entity (sem BaseEntity) | 4 | 4 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 3. Endpoints | endpoints mapeados / anotações @GET/@POST/@PUT/@PATCH/@DELETE em os-rest | 13 | 13 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 3. Telas FE | telas mapeadas / rotas de FE no repo | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 4. Eventos publicados | tipos de evento mapeados / classes em domain/event (sem a interface base) | 7 | 7 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 4. Eventos consumidos | tipos tratados no switch do consumidor / tipos citados na documentação como recebidos | 4 | 4 (+1 não tratado: ExecucaoFinalizada) | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 4. Observers/listeners | @Observes mapeados / @Observes em src/main | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 5. Drift API×FE | divergências API×FE / FE no repo (não aplicável) | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. DB — triggers | triggers mapeados / detectados (CREATE TRIGGER) | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. DB — SPs/funções | SPs/funções mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. DB — CHECK | CHECKs mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. DB — views | views mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. Jobs agendados | jobs mapeados / detectados (@Scheduled: OutboxRelayJob, OsInboundSqsConsumer.poll) | 2 | 2 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. Tabelas de configuração | tabelas de config mapeadas / detectadas por nome | 0 | 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| 6. Proxy imperativo | métodos públicos de escrita do OrdemDeServicoService com ≥1 candidata / total | 11 | 11/11 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| Infra | arquivos de infra lidos / versionados (terraform .tf 11, k8s 8, workflows 3) | 22 | 19 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| Docs de integração | docs lidos / docs versionados (API_E_EVENTOS, PLANO, ajustes Execution, events/README, 1 schema por amostragem de 8) | 12 | 11 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| Rodada — densidade | traceability_density: âncoras [arquivo:linha] ÷ (candidatas 49 + PEND 10) | 217 âncoras | 3.68 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| Rodada — força | distribuição confirmed / inferred / gap | 59 | 44 / 5 / 10 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |
| Rodada — unknowns | U abertas / evidence-qualified / resolvidas | 15 | 11 / 4 / 0 | 2026-12-17 | Mekano-OS-Service-API @ b368afb |

Fora da cobertura declarada: testes (13 arquivos `*Test.java`), coleção Newman, `scripts/` (mock-monolith, JWT de teste, localstack), `terraform/database` (data.tf, outputs.tf, providers.tf), `docs/events/schemas` além do envelope de entrada e de DiagnosticoFinalizado. Fase 3 (Lambda de autenticação CPF, infra K8s, infra de banco) fora de escopo (charter §9).
