# COVERAGE — BC Observability (Mekano-infrastructure-Observability)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Contagens por inspeção determinística (git ls-files/grep/leitura); sem grafo de código.

## Rodada 2026-12-19 (full, staged) — Mekano-infrastructure-Observability @ 7ca89b9

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 2. Model | arquivos Terraform lidos / existentes em `terraform/` (alb, alloy, loki, prometheus, security_groups, variables, ecs_task, service-discovery-ssm, service_discovery, ecs_service, ecs_cluster, vpc; 14 demais por listagem) | 26 | 12 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 3. Dashboards | dashboards mapeados / dashboards em `grafana/dashboards` (4; só nomes e métricas principais lidas; JSONs não lidos linha a linha) | 4 | 4 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 4. Alertas | regras de alerta mapeadas / regras em `alerting.yml` | 5 | 5 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 4. Contact points e políticas | contact points + políticas mapeados / existentes | 2 | 2 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 5. Config de coleta | arquivos Prometheus/Alloy lidos / existentes (prometheus.yml, docker-entrypoint.sh; config.alloy, config.cluster.alloy e config.gateway.alloy lidos em parte; config.alloy só por README) | 5 | 2 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 6. Workflows | workflows lidos / existentes (cd.yml, terraform.yml) | 2 | 2 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9 |
| 7. Drift | contratos comparados / identificados (rótulo `service_name`; SSM de métricas; token de ingestão; microsserviços × alvos) | 4 | 4 | 2026-12-19 | Mekano-infrastructure-Observability @ 7ca89b9; Mekano-Infrastructure-K8s @ 6850983; Mekano-OS-Service-API @ b368afb |

Não lidos integralmente: `terraform/docs/*`, `terraform/bootstrap/*`, `observability/docs/estrutura_dashboard.md`, Dockerfiles. Nada foi executado.
