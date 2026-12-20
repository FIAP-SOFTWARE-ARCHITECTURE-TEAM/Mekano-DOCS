# COVERAGE — BC Serverless (Mekano-Serverless)

> Observação datada e comparável entre rodadas (KNOWLEDGE.md P-11). Cada linha: definição da contagem + resultado + data + hash. Contagens por inspeção determinística (git ls-files/grep/leitura); sem grafo de código. Densidade = âncoras da fila ÷ (candidatas RN + PEND).

## Rodada 2026-12-19 (full, staged) — Mekano-Serverless @ e1d22b8

| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 1. Stack | repos analisados / repos alvo da rodada | 1 | 1 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 2. Model | classes de domínio mapeadas / records+exceções em `domain/` (Customer, AuthenticationResult, 2 exceções, 2 portas) | 6 | 6 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 2. Model | tabelas próprias / tabelas do repo (nenhuma; só lê a view `auth_customer_view`) | 0 | 0 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 3. Endpoints | handlers mapeados / handlers Lambda (`AuthLambda`; rota `POST /auth/token` vem do gateway) | 1 | 1 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 3. Telas FE | telas / rotas de FE | 0 | 0 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 4. Validações | validadores mapeados / validadores no código (`CpfValidator`) | 1 | 1 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 4. Eventos | publicados / consumidos | 0 | 0 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| 5. Drift serviço×serviço | contratos comparados / contratos identificados (view do legado V40 e do Registry; claims × specs; rota do login) | 3 | 3 | 2026-12-19 | Mekano-Serverless @ e1d22b8; Mekano-API @ 96d66e5; Mekano-Registry-Service-API @ 2305a99 |
| 6. IaC/CD | arquivos de IaC e CI lidos / existentes (main.tf, data.tf, variables.tf, outputs.tf, backend.tf, bootstrap, deploy.yml; `oidc-debug.yml`, `iam/*.json` só por amostra) | 11 | 9 | 2026-12-19 | Mekano-Serverless @ e1d22b8 |
| Fila | âncoras / (RN + PEND) | 52 | 26 | 2026-12-19 | densidade ≈ 2,0 |

Não lidos integralmente: `scripts/generate-keys.ps1`, `infra/iam/deploy-policy.json`, testes (`src/test`, 4 arquivos; só consultado o teste de verificação do JWT). Nenhum código foi executado.
