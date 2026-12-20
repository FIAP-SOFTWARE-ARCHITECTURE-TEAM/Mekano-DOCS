# COVERAGE — BC Infra-K8s (Mekano-Infrastructure-K8s)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Contagens por inspeção determinística (git ls-files/grep/leitura); sem grafo de código.

## Rodada 2026-12-19 (full, staged) — Mekano-Infrastructure-K8s @ 6850983

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-19 | Mekano-Infrastructure-K8s @ 6850983 |
| 2. Model | arquivos Terraform do state principal lidos / existentes (main, ebs-csi, serverless-oidc-role, observability-secret-access, backend, outputs, providers, variables, versions) | 9 | 6 | 2026-12-19 | Mekano-Infrastructure-K8s @ 6850983 |
| 2. Model | arquivos Terraform do gateway lidos / existentes (api-gateway, integrations, routes; data, permissions, vpc-link, variables, outputs, providers, backend, versions por amostra) | 11 | 5 | 2026-12-19 | Mekano-Infrastructure-K8s @ 6850983 |
| 3. Manifestos | manifestos `k8s/` lidos / existentes (configmap, secret, deployment, hpa, ingress, namespace, evolution; evolution-config, evolution-secret, service, alloy-logs por amostra) | 11 | 8 | 2026-12-19 | Mekano-Infrastructure-K8s @ 6850983 |
| 4. Workflows | workflows lidos / existentes (cd.yml, seed-demo, ci por cabeçalho; terraform, gateway, gateway-base, obs-agent, debug, fix-node só por cabeçalho) | 9 | 3 | 2026-12-19 | Mekano-Infrastructure-K8s @ 6850983 |
| 5. Drift | contratos comparados / identificados (README × Terraform de rede; namespace × shared-infra; rota de login × shared-infra) | 3 | 3 | 2026-12-19 | Mekano-Infrastructure-K8s @ 6850983; mekano-shared-infra @ f5e0fc4 |

Não lidos integralmente: `cd.yml` (≈ 900 linhas; lidos cabeçalho, trava, SSM, segredos, deploy), `docs/RUNBOOK.md` (amostra), `evolution-*.yaml`, `scripts/gerar-trafego-demo.ps1`. Nada foi executado.
