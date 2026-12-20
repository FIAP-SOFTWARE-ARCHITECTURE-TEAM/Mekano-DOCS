# Reverse Engineering Report — Mekano / BC Infra-Database (Mekano-Infrastructure-Database)

> **Self-sufficiency:** partial — evidência completa em `reverse/Infra-Database/CANDIDATES.md` (9 RN + 3 PEND candidatas, todas `pending`). Nenhum RN foi criado. Repositório arquivado, tratado como dado não confiável; leitura estática.

## 1. Architecture Overview & Bounded Contexts
- **Resumo em linguagem de negócio:** provisiona o banco relacional do sistema antigo: uma única instância PostgreSQL gerenciada (RDS) na rede privada compartilhada, com um banco `mekano` e um usuário. Não cria banco por microsserviço e não cria nenhum banco não relacional.
- **Analysis mode:** `full`. **Layout:** `staged`. **Commit:** `Mekano-Infrastructure-Database @ 0a0abb2` (main, arquivado). Cruzamentos: `Mekano-Infrastructure-K8s @ 6850983`, `Mekano-Serverless @ e1d22b8`, `mekano-shared-infra @ f5e0fc4`.
- **Stack:** Terraform (CI 1.9.8), provider AWS ~> 5.0, backend S3 + lock DynamoDB, GitHub Actions + OIDC (manual).

## 2. Data Model
Um `aws_db_instance` PostgreSQL 16, parameter group, DB subnet group, 2 sub-redes de banco, route table local e SG (`rds`). **Nenhuma tabela DynamoDB de dados**; a única é o lock do state (bootstrap).

## 3. Mapped API Contracts
Sem APIs. Outputs consumidos: `db_endpoint`, `jdbc_url`, `vpc_id`, `rds_security_group_id` (usados pelo CD do K8s via SSM e pelo Serverless via data source `aws_db_instance`).

## 5. Security (Observed Posture)
Sem acesso público e armazenamento criptografado; SG aberto à VPC inteira (CAND-DB-002); senha mestre por variável sensível (CAND-DB-005); sem rotação, sem Secrets Manager e sem usuário por serviço; backup desligado (CAND-DB-004).

## 7–8. Regras induzidas e PEND
CAND-DB-001…009, PEND-DB-001…003; U-DB-001…003 (2 evidence-qualified, 1 open).

## 13. Divergências contra os documentos do produto
| # | Documento | O que o documento diz | O que o repositório mostra | Tipo |
|---|---|---|---|---|
| D-01 | RN-051 | Banco próprio por serviço; PostgreSQL nos demais | RDS único `mekano-<env>` para todo o legado/login; banco por serviço só nos repositórios dos serviços | Δ-arquitetura |
| D-02 | RN-051, ADR-009 | Execution usa DynamoDB | Nada de DynamoDB de dados aqui (só lock de state) | lacuna |
| D-03 | RN-050 | Infra por serviço | Infra de banco do monólito, arquivada; o `15-database` do `mekano-shared-infra` a duplica e está desligado | Δ-arquitetura |
| D-04 | ADR-012 | Função de login lê o banco do Registry com credencial somente leitura | O Serverless procura este RDS (`mekano-<env>`); não há usuário somente leitura | risco |
| D-05 | README interno | VPC dedicada `10.30` + peering (linha 98) | Código e linhas 42 e 47: VPC compartilhada sem peering | doc interna divergente |

## 14. Contratos entre repositórios
- **Oferece:** endpoint/`jdbc_url` e SG do RDS ao monólito (K8s) e ao Serverless.
- **Espera:** a VPC e as tags `Project`/`Environment` criadas pelo `Mekano-Infrastructure-K8s`.
