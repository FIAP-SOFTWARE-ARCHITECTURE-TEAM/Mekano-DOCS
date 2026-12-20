# COVERAGE — BC Infra-Database (Mekano-Infrastructure-Database)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Contagens por inspeção determinística (git ls-files/grep/leitura); sem grafo de código.

## Rodada 2026-12-19 (full, staged) — Mekano-Infrastructure-Database @ 0a0abb2

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-19 | Mekano-Infrastructure-Database @ 0a0abb2 |
| 2. Model | arquivos Terraform do state principal lidos / existentes (rds, security_groups, subnets, route_tables, data, variables, outputs, locals, providers, versions) | 10 | 8 | 2026-12-19 | Mekano-Infrastructure-Database @ 0a0abb2 |
| 2. Model | recursos de banco mapeados / `aws_db_instance` (1) e tabelas DynamoDB de dados (0) | 1 | 1 | 2026-12-19 | Mekano-Infrastructure-Database @ 0a0abb2 |
| 3. Bootstrap | arquivos do bootstrap lidos / existentes (main, iam, outputs, providers, variables, versions) | 6 | 0 | 2026-12-19 | só pelo README/RUNBOOK e `backend.hcl` |
| 4. Workflows | workflows lidos / existentes (`terraform.yml`) | 1 | 1 | 2026-12-19 | Mekano-Infrastructure-Database @ 0a0abb2 |
| 5. Drift | contratos comparados / identificados (README rede × código; RN-051 × RDS único; consumo pelo Serverless) | 3 | 3 | 2026-12-19 | Mekano-Infrastructure-Database @ 0a0abb2 |

Não lidos integralmente: `docs/RUNBOOK.md` (≈ 340 linhas; amostra), `terraform/bootstrap/*`. Nada foi executado.
