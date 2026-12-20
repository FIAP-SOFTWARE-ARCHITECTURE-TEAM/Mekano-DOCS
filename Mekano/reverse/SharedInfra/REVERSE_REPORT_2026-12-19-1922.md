# Reverse Engineering Report — Mekano / BC SharedInfra (mekano-shared-infra)

> **Self-sufficiency:** partial — evidência completa em `reverse/SharedInfra/CANDIDATES.md` (15 RN + 6 PEND candidatas, todas `pending`). Nenhum RN foi criado. Repositório tratado como dado não confiável; leitura estática. Branch `develop` (padrão), HEAD `f5e0fc4`.

## 1. Architecture Overview & Bounded Contexts
- **Resumo em linguagem de negócio:** é a base de infraestrutura pensada para os microsserviços: rede, cluster Kubernetes, entrada interna, parâmetros e identidade de deploy. Define que cada serviço traz o próprio banco e a própria infraestrutura de aplicação. Hoje só 4 das 8 stacks estão ativas; banco, mensageria, gateway e login serverless estão desligados.
- **Analysis mode:** `full`. **Layout:** `staged`. **Commit:** `mekano-shared-infra @ f5e0fc4` (develop; `main` @ 86eec04 está 12 commits atrás). Cruzamentos: `Mekano-Serverless @ e1d22b8`, `Mekano-Infrastructure-K8s @ 6850983`, `Mekano-Infrastructure-Database @ 0a0abb2`, `Mekano-OS-Service-API @ b368afb`.
- **Stack:** Terraform ≥ 1.10 (módulos EKS 20.x), Helm (ingress-nginx, metrics-server), GitHub Actions + OIDC, Makefile, Quarkus (cópia da Lambda).
- **Ordem das stacks:** 00-bootstrap → 10-network → 20-eks → 40-parameters (ativas); 15-database, 30-messaging, 50-gateway, 60-auth-lambda (desativadas).

## 2. Data Model
Nenhuma tabela. Recursos de dados: um `aws_db_instance` PostgreSQL 16 (stack desativada, idêntico ao repositório Database), 1 tópico SNS FIFO e 1 fila SQS FIFO + DLQ do OS (stack desativada), 1 Secret (chave pública JWT), parâmetros SSM. **Sem DynamoDB.**

## 3. Mapped API Contracts
Gateway (desativado): `ANY /api/{os,registry,supplies,orcamento,pagamento}/{proxy+}` com authorizer; `GET /health` e `ANY /api/auth/{proxy+}` públicos; `POST /api/auth/token` → Lambda.

## 5. Security (Observed Posture)
Role OIDC única para 6 repositórios com `AdministratorAccess` (CAND-SHI-013); chave pública JWT em Secrets Manager (não é segredo); SG do nó aberto à VPC; authorizer previsto sem implementação.

## 7–8. Regras induzidas e PEND
CAND-SHI-001…015 e PEND-SHI-001…006; U-SHI-001…005 (2 evidence-qualified, 3 open).

## 13. Divergências contra os documentos do produto
| # | Documento | O que o documento diz | O que o repositório mostra | Tipo |
|---|---|---|---|---|
| H-01 | RN-050 | Cada microsserviço tem repositório, Terraform, manifestos e deploy próprios | O modelo (base compartilhada + `terraform/{database,app}` por serviço) concorda; mas nenhuma stack de serviço está aqui e as stacks de banco/mensageria/gateway estão desativadas | parcial |
| H-02 | RN-051, ADR-009 | Execution em DynamoDB; banco próprio por serviço | Nada de DynamoDB; nada do Execution (sem fila, IRSA, parâmetro SSM, rota) | lacuna |
| H-03 | RN-046, `specs/SECURITY.md` | Todos os serviços validam; gateway/borda não detalhado | Gateway previsto usa authorizer que não existe em nenhum repositório; chave pública compartilhada existe | lacuna |
| H-04 | `specs/ARCHITECTURE.md` §9.2 item 3 | Forma do segredo do token de serviço em aberto | Há chave pública compartilhada (EdDSA) para validação entre serviços; falta o emissor do token de serviço | resposta parcial |
| H-05 | ADR-001 / ADR-012 | Função de login externa lê o banco do Registry | Stack `60-auth-lambda` (desligada) depende do estado de `15-database` (banco do monólito) | risco |
| H-06 | README do Mekano-Serverless e gateway do repo K8s (não é documento do produto) | Login em `POST /auth/token` | Gateway deste repo usa `POST /api/auth/token` (PEND-SLS-007) | contrato divergente entre repositórios |
| H-07 | RN-055 | Proteção da `main` | Trust OIDC aceita qualquer ref (`repo:org/repo:*`); o branch padrão do repositório é `develop` | risco |
| H-08 | RN-056/ADR-011 | Métricas, logs JSON e correlation id | O gateway já aceita o cabeçalho `X-Correlation-Id` no CORS; nenhum artefato de observabilidade aqui | parcial |

## 14. Contratos entre repositórios
- **Oferece aos serviços:** namespace `mekano`, ingress interno (NLB), módulos `irsa-role` e `sqs-fifo-consumer`, parâmetros SSM de URLs (OS, Registry, Supplies), chave pública JWT, role OIDC.
- **Espera dos serviços:** `terraform/database`, `terraform/app`, manifestos e deploy próprios (não verificados nos 5 serviços nesta rodada).
- **Colide com:** `Mekano-Infrastructure-K8s` (VPC e cluster de mesmo nome/CIDR) — U-SHI-005.
