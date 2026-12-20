# COVERAGE — BC Execution (Mekano-Execution-Service-API)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (glob/grep/leitura); sem grafo de código.

## Rodada 2026-12-17 (full, staged) — Mekano-Execution-Service-API @ 45230a7

> Densidade = âncoras `[arquivo:linha @hash]` da fila ÷ (candidatas RN + PEND). Terraform e k8s não existem no repositório (0/0).
| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 2. Model | tabelas mapeadas / tabelas em migrations (V1–V4) | 4 | 4 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 2. Model | entidades JPA mapeadas / classes concretas de entidade (BaseEntity é abstrata) | 4 | 4 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 3. Endpoints | endpoints mapeados / anotações HTTP em execution-rest (ExecucaoResource 12 + FilaResource 5) | 17 | 17 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 3. Telas FE | telas mapeadas / rotas de FE no repositório | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 4. Eventos publicados | tipos mapeados / tipos publicados (ExecucaoFinalizada) | 1 | 1 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 4. Eventos consumidos | tipos tratados / tipos reconhecidos pelo parser (OrdemDeServicoCriada, OsTransitioned, OSExecucaoIniciada, OSFinalizada, OSCancelada; demais viram EventoDesconhecido) | 5 | 5 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 4. Observers CDI | @Observes mapeados / @Observes em src/main | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 5. Drift API×FE | divergências API×FE / FE no repositório (não aplicável) | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 5. Drift serviço×serviço | contratos comparados e registrados na §6 / contratos Execution×OS identificados | 8 | 8 | 2026-12-17 | Execution @ 45230a7; OS @ b368afb |
| 6. DB — triggers | triggers mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 6. DB — SPs/funções | SPs/funções mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 6. DB — CHECK | CHECKs mapeados / detectados (V1 4: status, fase, prioridade, pausa; V2 2; V3 0; V4 1) | 7 | 7 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 6. DB — views | views mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 6. Jobs agendados | @Scheduled mapeados / detectados (FinalizacaoTimeoutJob, ReconciliacaoJob, OutboxRelayJob, OsEventSqsConsumer) | 4 | 4 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 6. Tabelas de configuração | tabelas de config mapeadas / detectadas por nome (parâmetros ficam em application.properties) | 0 | 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| 6. Proxy imperativo | métodos públicos de escrita dos services com ≥1 candidata / total (ExecucaoService 11, OsEventService 1, FinalizacaoMonitorService 2, OutboxRelayService 1) | 15 | 15/15 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| Infra | arquivos de infra lidos / versionados (workflow 1, Dockerfile, docker-compose, .env.example, script LocalStack; Terraform 0 e k8s 0 — inexistentes) | 5 | 5 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| Docs | docs lidos / docs versionados (07, 08, ADR-005, integracoes 4, events README e schema; 00–06, ADR 001–004/006–008, postman e README não lidos) | 25 | 9 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| Round — density | traceability_density: âncoras da fila ÷ (candidatas RN + PEND) | 217 âncoras | 3.95 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| Round — força | distribuição confirmed / inferred / gap | 55 | 39 / 2 / 14 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
| Round — unknowns | U abertas / evidence-qualified / resolvidas | 13 | 8 / 5 / 0 | 2026-12-17 | Mekano-Execution-Service-API @ 45230a7 |
- Fora da cobertura declarada: 18 arquivos de teste (153 `@Test`; só nomes de OsEventServiceTest e 2 trechos de ExecucaoTest), docs 00–06, ADR-001…004/006…008, README.md, AGENTS.md, mapeadores/entidades (exceto `@Version`), `Messages.java` e coleção Postman (README de 1 arquivo).
