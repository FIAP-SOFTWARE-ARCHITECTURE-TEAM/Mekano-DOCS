# Reverse Engineering Report — Mekano / BC Infra-K8s (Mekano-Infrastructure-K8s)

> **Self-sufficiency:** partial — evidência completa em `reverse/Infra-K8s/CANDIDATES.md` (13 RN + 5 PEND candidatas, todas `pending`). Nenhum RN foi criado. Repositório arquivado, tratado como dado não confiável; leitura estática.

## 1. Architecture Overview & Bounded Contexts
- **Resumo em linguagem de negócio:** é a infraestrutura de execução do sistema antigo (monólito `Mekano-API`): rede, cluster Kubernetes, porta de entrada pública (API Gateway), implantação automática e o WhatsApp (Evolution API). Não contém nada dos cinco microsserviços.
- **Analysis mode:** `full`. **Layout:** `staged`. **Commit:** `Mekano-Infrastructure-K8s @ 6850983` (main, arquivado). Cruzamentos: `mekano-shared-infra @ f5e0fc4`, `Mekano-Serverless @ e1d22b8`, `Mekano-API @ 96d66e5`.
- **Stack:** Terraform ≥ 1.10 (módulos VPC 5.21.0 e EKS 20.37.2), EKS 1.34, ingress-nginx por Helm, HPA, GitHub Actions + OIDC; estado em S3 com `use_lockfile` (sem DynamoDB).
- **Estrutura:** `terraform/` (VPC, EKS, EBS CSI, roles OIDC), `terraform/gateway/` (estado separado do API Gateway), `k8s/`, 8 workflows.

## 2. Data Model
Nenhum recurso de dados provisionado aqui (o RDS está em `Mekano-Infrastructure-Database`). **Sem DynamoDB** de dados no repositório (RUNBOOK:47 afirma explicitamente: "não há DynamoDB neste repo").

## 3. Mapped API Contracts
Rotas do gateway: `POST /auth/token` (Lambda), `ANY /`, `ANY /{proxy+}` (monólito). Sem authorizer. Workflows: cd (push main), terraform, gateway, gateway-base, obs-agent, seed-demo, debug, fix-node (manuais) e ci (PR).

## 5. Security (Observed Posture)
JWT do monólito por Secret montado (CAND-K8S-004); segredos criados no CD a partir de GitHub Secrets (CAND-K8S-005); role Terraform com `AdministratorAccess` e `cluster-admin` ao GitHub Actions (PEND-K8S-005); gateway sem authorizer (PEND-K8S-003); endpoint do cluster público.

## 7–8. Regras induzidas e PEND
CAND-K8S-001…013 e PEND-K8S-001…005 em `CANDIDATES.md`. U-K8S-001…005 em `UNKNOWNS.md` (2 evidence-qualified, 3 open).

## 13. Divergências contra os documentos do produto
| # | Documento | O que o documento diz | O que o repositório mostra | Tipo |
|---|---|---|---|---|
| K-01 | RN-050 | Cada microsserviço tem infraestrutura, manifestos e deploy próprios | Este repositório é infra única do monólito; nenhum manifesto dos 5 serviços aqui | Δ-arquitetura (repo não atende RN-050; serve de referência) |
| K-02 | RN-051, ADR-009 | Execution em DynamoDB | Nenhum DynamoDB de dados neste repo (nem em Database, Observability, Serverless, shared-infra; só tabelas de lock de state) | lacuna |
| K-03 | ADR-002 | Infra do monólito desligada de propósito | `.infra-action` deste repo = `apply` e o CD roda a cada push (PEND-K8S-004) | a confirmar |
| K-04 | RN-046 | Todo serviço exige autenticação e perfil | Gateway sem authorizer; só o monólito valida | risco |
| K-05 | `specs/ARCHITECTURE.md` (JWT, chave pública por Secret K8s) | Serviços validam com chave pública montada por Secret | O padrão existe só para o monólito (`publicKey.pem`); nada para os 5 serviços | lacuna |
| K-06 | README deste repo | VPC de banco `10.30.0.0/16` + peering | `main.tf:10` e README do Database: VPC única `10.20.0.0/16`, sem peering | doc interna divergente |

## 14. Contratos entre repositórios
- **Oferece ao Serverless:** VPC/sub-redes privadas com tag `kubernetes.io/role/internal-elb=1`, role OIDC do deploy e rota `POST /auth/token`.
- **Oferece à Observabilidade:** SSM `/mekano/<env>/gateway/metrics-url` (métricas do monólito) e o agente Alloy; consome o ALB, o SSM `loki-push-url` e o secret `mekano/observability/alloy-ingest-token`.
- **Consome do Database:** `DB_ENDPOINT` (SSM `/mekano/db/endpoint` ou variável).
