# COVERAGE — BC SharedInfra (mekano-shared-infra)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Contagens por inspeção determinística (git ls-files/grep/leitura); sem grafo de código.

## Rodada 2026-12-19 (full, staged) — mekano-shared-infra @ f5e0fc4 (develop)

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-19 | mekano-shared-infra @ f5e0fc4 |
| 2. Model | stacks lidas / stacks existentes (00-bootstrap, 10-network, 15-database, 20-eks, 30-messaging, 40-parameters, 50-gateway, 60-auth-lambda) | 8 | 8 | 2026-12-19 | mekano-shared-infra @ f5e0fc4 |
| 2. Model | módulos lidos / módulos (`irsa-role`, `sqs-fifo-consumer`; só variáveis e recursos do segundo) | 2 | 2 | 2026-12-19 | mekano-shared-infra @ f5e0fc4 |
| 2. Model | recursos de dados / `aws_db_instance` (1, desativado) e DynamoDB (0) | 1 | 1 | 2026-12-19 | mekano-shared-infra @ f5e0fc4 |
| 3. Manifestos | manifestos `k8s/` lidos / existentes (namespaces, base-network-policies) | 2 | 2 | 2026-12-19 | mekano-shared-infra @ f5e0fc4 |
| 4. Workflows | workflows lidos / existentes (cd.yml, ci.yml em parte) | 2 | 2 | 2026-12-19 | mekano-shared-infra @ f5e0fc4 |
| 4. Código da Lambda | arquivos de `lambdas/auth` / diferença contra Mekano-Serverless (`diff -rq`: nenhuma em src/pom/sql/events/scripts) | 22 | 22 | 2026-12-19 | mekano-shared-infra @ f5e0fc4; Mekano-Serverless @ e1d22b8 |
| 5. Drift | contratos comparados / identificados (rota do login; namespace; versão do EKS; VPC/cluster duplicados com o repo K8s; parâmetros × serviços) | 5 | 5 | 2026-12-19 | mekano-shared-infra @ f5e0fc4; Mekano-Infrastructure-K8s @ 6850983 |

Não lidos integralmente: `docs/RUNBOOK.md` (só índice), `stacks/*/outputs.tf`, `stacks/15-database/{subnets,route_tables,security_groups}.tf`, `ci.yml` (cabeçalho). Nada foi executado.
