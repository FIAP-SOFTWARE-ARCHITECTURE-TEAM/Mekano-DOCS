# COVERAGE — BC Billing (Mekano-Billing-Service-API)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (glob/grep/leitura); sem grafo de código.

## Rodada 2026-12-17 (full, staged) — Mekano-Billing-Service-API @ 0e34086

> Contagem por inspeção determinística (glob/grep/leitura); sem grafo de código. Densidade = âncoras `[arquivo:linha @hash]` ÷ (candidatas + PEND).
| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 2. Model | tabelas mapeadas / tabelas em migrations (V1–V5) | 5 | 5 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 2. Model | entidades JPA mapeadas / classes *Entity | 5 | 5 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 3. Endpoints | endpoints mapeados / anotações @GET/@POST em billing-rest | 19 | 19 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 3. Telas FE | telas mapeadas / rotas de FE no repo | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 4. Eventos publicados | tipos mapeados / classes em domain/event (PagamentoConfirmadoEvent; PedidoPagamentoCriadoEvent é CDI interno) | 2 | 2 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 4. Eventos consumidos | tipos tratados por consumidor / tipos citados como recebidos (DiagnosticoFinalizado) | 1 | 0 (consumidor inexistente) | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 4. Observers | @Observes mapeados / @Observes em src/main | 1 | 1 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 5. Drift API×FE | divergências API×FE / FE no repo (não aplicável) | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. DB — triggers | triggers mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. DB — SPs/funções | SPs/funções mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. DB — CHECK | CHECKs mapeados / detectados (V1 3, V2 2, V3 3, V4 1, V5 3) | 12 | 12 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. DB — views | views mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. Jobs agendados | @Scheduled mapeados / detectados (nenhum) | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. Tabelas de configuração | tabelas de config mapeadas / detectadas por nome | 0 | 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| 6. Proxy imperativo | métodos públicos de escrita dos 4 services com ≥1 candidata / total (Orcamento 3, Pagamento 2, PedidoPagamento 6, Webhook 1) | 12 | 12/12 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| Infra | arquivos de infra lidos / versionados (terraform .tf app 6 + database 5; k8s 8; workflows 3) | 22 | 16 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| Docs | docs lidos / docs versionados (ajustes-Execution integral; 00, 01, 02, 03, 05, 08 por leitura dirigida; README e 04/06/07 não lidos) | 11 | 7 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| Round — density | traceability_density: âncoras ÷ (candidatas 42 + PEND 20) | 253 âncoras | 4.08 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| Round — força | distribuição confirmed / inferred / gap | 62 | 40 / 2 / 20 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
| Round — unknowns | U abertas / evidence-qualified / resolvidas | 8 | 5 / 3 / 0 | 2026-12-17 | Mekano-Billing-Service-API @ 0e34086 |
- Fora da cobertura declarada: 11 arquivos `*Test.java` (apenas 1 âncora amostrada), 3 coleções Postman (1 amostrada para segredos), `.github/workflows/README.md`, `outputs.tf`/`providers.tf` dos dois stacks Terraform, `k8s/base/kustomization.yaml` e `service.yaml`, `mvnw`.
