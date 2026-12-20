# COVERAGE — BC Registry (Mekano-Registry-Service-API)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (glob/grep/leitura); sem grafo de código. Densidade = âncoras `[arquivo:linha @hash]` da fila ÷ (candidatas RN + PEND).

## Rodada 2026-12-17 (full, staged) — Mekano-Registry-Service-API @ 2305a99

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 2. Model | tabelas mapeadas / tabelas em migrations (V1–V4; V5 é seed) | 4 | 4 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 2. Model | entidades JPA mapeadas / classes concretas de entidade (BaseEntity é a base) | 4 | 4 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 3. Endpoints | endpoints mapeados / anotações HTTP em registry-rest (Cliente 6, Veículo 6, Peça 6, Serviço 6, PecaBatch 1; não conta /q/*) | 25 | 25 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 3. Telas FE | telas mapeadas / rotas de FE no repositório | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 4. Eventos publicados | tipos mapeados / tipos publicados | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 4. Eventos consumidos | tipos tratados / tipos consumidos | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 4. Observers CDI | @Observes mapeados / @Observes em src/main | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 5. Drift API×FE | divergências API×FE / FE no repositório (não aplicável) | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 5. Drift serviço×serviço | contratos comparados na §6/§13/§14 / contratos Registry×OS e Registry×Supplies identificados (OS: 4 consultas; Supplies: 1 lote) | 5 | 5 | 2026-12-17 | Registry @ 2305a99; OS @ b368afb; Supplies @ 1b286b3 |
| 5. Drift vs legado | cadastros comparados / cadastros do monólito (cliente, veículo, serviço, peça) | 4 | 4 | 2026-12-17 | Registry @ 2305a99; Mekano-API @ 96d66e5 |
| 6. DB — triggers | triggers mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. DB — SPs/funções | SPs/funções mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. DB — CHECK | CHECKs mapeados / detectados (V3 1: valor>0; V4 1: valor>0) | 2 | 2 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. DB — índices únicos parciais | índices parciais mapeados / detectados (cpf, placa, código, nome; todos `WHERE is_active AND deleted_at IS NULL`) | 4 | 4 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. DB — views | views mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. Jobs agendados | @Scheduled mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. Tabelas de configuração | tabelas de config mapeadas / detectadas por nome | 0 | 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| 6. Proxy imperativo | métodos públicos de escrita dos services com ≥1 candidata / total (Cliente 4, Veículo 4, Peça 4, Serviço 4) | 16 | 16/16 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| Infra | arquivos de infra lidos / versionados (Terraform 10 `.tf` — app 5, database 5; workflows 3; Dockerfile; compose 2; .env.example; k8s 0 — inexistente) | 17 | 17 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| Docs | docs lidos / docs versionados (00-escopo, 01-arquitetura trecho, 07, ADR-004/005 trechos, database/VARIAVEIS trecho; demais não lidos) | 25 | 6 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| Round — density | traceability_density: âncoras da fila ÷ (candidatas RN + PEND) | 152 âncoras | 2.67 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| Round — força | distribuição confirmed / inferred / gap (RN 42 + PEND 15) | 57 | 38 / 4 / 15 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |
| Round — unknowns | U abertas / evidence-qualified / resolvidas | 13 | 8 / 5 / 0 | 2026-12-17 | Mekano-Registry-Service-API @ 2305a99 |

- Fora da cobertura declarada: arquivos de teste (módulos domain, application, infrastructure, rest — nomes e contagens não lidos a fundo), coleção Postman, mapeadores MapStruct, `docs/01..06` (exceto trechos), ADR-001…003, README.md, script E2E (só 1 linha), Terraform das pastas `database/` (apenas rds.tf e variáveis lidos), `.terraform.lock.hcl`.
