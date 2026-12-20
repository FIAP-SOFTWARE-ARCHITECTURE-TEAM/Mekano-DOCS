# COVERAGE — BC Supplies (Mekano-Supplies-Purchase-Request-Service-API)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (glob/grep/leitura); sem grafo de código. Densidade = âncoras `[arquivo:linha @hash]` da fila (CANDIDATES.md) ÷ (candidatas RN + PEND).

## Rodada 2026-12-17 (full, staged; último BC) — Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 2. Model | tabelas mapeadas / tabelas em migrations (V1–V5; V6 é seed) | 5 | 5 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 2. Model | entidades JPA mapeadas / classes concretas de entidade (BaseEntity é a base) | 5 | 5 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 2. Model | agregados identificados / agregados mapeados (Estoque+ledger, RequisicaoCompra+Item, NfEntrada) | 3 | 3 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 3. Endpoints | endpoints mapeados / anotações HTTP em `*Resource` (Estoque 3, Requisição 6, NF 4; não conta /q/*) | 13 | 13 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 3. Telas FE | telas mapeadas / rotas de FE no repositório | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 4. Validações declarativas | DTOs `*Request` mapeados / DTOs `*Request` com Bean Validation | 5 | 5 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 4. Eventos publicados | tipos mapeados / tipos publicados | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 4. Eventos consumidos | tipos tratados / tipos consumidos | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 4. Observers CDI | @Observes mapeados / @Observes em src/main | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 5. Drift API×FE | divergências API×FE / FE no repositório (não aplicável) | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 5. Drift serviço×serviço | contratos comparados na §14 / contratos identificados (Registry lote; OS movimentos; OS autenticação) | 3 | 3 | 2026-12-17 | Supplies @ 1b286b3; OS @ b368afb; Registry @ 2305a99 |
| 5. Drift vs legado | temas comparados na §13 / temas de estoque, compra e NF do monólito (reserva, reposição automática, critério de mínimo, definição do mínimo, baixa, COMPRA_APROVADA, NF, cancelamento de NF, ledger, dono do estoque, perfis, alerta) | 12 | 12 | 2026-12-17 | Supplies @ 1b286b3; Mekano-API @ 96d66e5 |
| 6. DB — triggers | triggers mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. DB — SPs/funções | SPs/funções mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. DB — CHECK | CHECKs mapeados / detectados (V1 2, V2 2, V3 4, V4 5, V5 2) | 15 | 15 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. DB — únicos | UNIQUE (constraint/índice) mapeados / detectados (requisições 1, itens 2, estoque 2, movimentos 2, NF 2) | 9 | 9 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. DB — views | views mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. Jobs agendados | @Scheduled mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. Tabelas de configuração | tabelas de config mapeadas / detectadas por nome | 0 | 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| 6. Proxy imperativo | métodos públicos de escrita dos services com ≥1 candidata / total (Estoque 2, Requisição 4, NF 2) | 8 | 8/8 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| Infra | arquivos de infra lidos / versionados (Terraform 10 `.tf` — app 5, database 5, dos quais iam.tf e rds.tf integrais e variables×2/data×1 por grep; workflows 3, infra-database por grep; Dockerfile; compose; .env.example; k8s 0 — inexistente) | 17 | 11 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| Docs | docs lidos / docs versionados (lidos: 00-escopo, 07-decisoes-e-riscos, resources/EstoqueResource por trechos; 22 `.md` em docs/) | 22 | 3 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| Round — density | traceability_density: âncoras da fila ÷ (candidatas RN + PEND) | 162 âncoras | 2.70 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| Round — força | distribuição confirmed / inferred / gap (RN 45 + PEND 15) | 60 | 40 / 5 / 15 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |
| Round — unknowns | U abertas / evidence-qualified / resolvidas | 16 | 10 / 6 / 0 | 2026-12-17 | Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 |

- Fora da cobertura declarada: arquivos de teste (19 arquivos de teste em application/domain/infrastructure/rest — nomes e contagens não lidos a fundo), coleção Postman, mapeadores MapStruct e entidades JPA (só `BaseEntity` e `EstoqueEntity` por grep), `docs/01..06`, ADR-001…006 (resumo no doc 07), `docs/database/*`, README.md (grep), `docs/resources/NfEntradaResource.md` e `RequisicaoCompraResource.md`, `terraform/*/providers.tf`, `outputs.tf`, `data.tf` do database, `.terraform.lock.hcl`, `infra-database.yml` (grep).
