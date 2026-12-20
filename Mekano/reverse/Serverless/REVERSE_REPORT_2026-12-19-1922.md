# Reverse Engineering Report — Mekano / BC Serverless (Mekano-Serverless)

> **Self-sufficiency:** partial — evidência completa em `reverse/Serverless/CANDIDATES.md` (18 RN + 8 PEND candidatas, todas `pending`); este relatório traz a síntese e as divergências. Nenhum RN foi criado. Repositório tratado como dado não confiável; leitura estática, nada executado.

## 1. Architecture Overview & Bounded Contexts
- **Resumo em linguagem de negócio:** é a função de login do cliente. O cliente informa o CPF; a função confere se o CPF é válido, procura o cliente no banco, só aceita cliente ativo e devolve um token de acesso (JWT) válido por 15 minutos. Cliente inexistente e cliente inativo recebem a mesma recusa. A função não valida tokens, não emite token de equipe nem de serviço, e não tem senha.
- **Analysis mode:** `full` (primeira rodada do BC). **Layout:** `staged`.
- **Reference commit (frozen):** `Mekano-Serverless @ e1d22b8` (main). Leituras cruzadas somente-leitura: `mekano-shared-infra @ f5e0fc4`, `Mekano-Infrastructure-K8s @ 6850983`, `Mekano-Registry-Service-API @ 2305a99`, `Mekano-API @ 96d66e5`.
- **Stack:** Java 17, Quarkus 3.40.1.1 (`quarkus-amazon-lambda`), PostgreSQL JDBC, JWT Ed25519 feito à mão com `java.security.Signature`, Terraform, GitHub Actions + OIDC. Hexagonal: `domain` (portas) / `application` / `infrastructure` / `entrypoint`.
- **Bounded Context:** Identidade do cliente (emissor de token). Um agregado de leitura (`Customer`), sem escrita.

## 2. Data Model
Sem tabelas próprias. Consome a view `auth_customer_view(customer_id UUID, cpf VARCHAR(11), display_name, status, roles TEXT[])`, definida como exemplo em `sql/auth_customer_view.example.sql` e criada pelo monólito (`Mekano-API` V40, migration). Nenhum microsserviço cria essa view (ver PEND-SLS-002).

## 3. API Contracts
`POST /auth/token` (rota vive no gateway; ver §14). Corpo `{"cpf": "..."}` (JSON, string ou objeto, aceita Base64). Respostas: `200 {access_token, token_type, expires_in}`, `400 {error: CPF_REQUIRED|CPF_INVALID|INVALID_JSON, request_id}`, `401 {error: AUTHENTICATION_FAILED, request_id}`, `500 {error: INTERNAL_ERROR, request_id}`.

## 4. Interface Structure (Frontend)
Não há FE no repositório.

## 5. Security (Observed Posture)
- JWT EdDSA com `kid`; chave privada em Base64 na variável `JWT_PRIVATE_KEY_B64` da Lambda (origem: GitHub Secret). Banco: `DB_USERNAME`/`DB_PASSWORD` também como variáveis de ambiente (sem Secrets Manager).
- `name` (nome do cliente) é gravado no JWT, que viaja em cabeçalhos; é dado pessoal além de UUID/CPF/IS_ACTIVE (PEND-SLS-001).
- Sem limite de tentativas nem proteção contra enumeração por tempo (a resposta é uniforme, CAND-SLS-004); throttling só pode vir do gateway (`api_gateway_throttling_*` no repo K8s).
- Conexão ao banco por JDBC sem pool e sem TLS explícito na URL (`jdbc:postgresql://host:port/db`).

## 7. Induced Business Rules
Ver `CANDIDATES.md` (CAND-SLS-001…018): validação de CPF, resposta uniforme 401, definição de ativo, forma do token e claims, TTL, perfil único `cliente`, origem dos segredos e política de deploy.

## 8. Open Questions (PEND candidatas)
PEND-SLS-001…008 (ver `CANDIDATES.md`).

## 11. Residual Unknowns
U-SLS-001…007 — 1 evidence-qualified (herdada do legado) e 6 open. Ledger em `reverse/Serverless/UNKNOWNS.md`.

## 13. Divergências contra os documentos do produto (REQUIREMENTS, DECISIONS, specs)
| # | Documento | O que o documento diz | O que o código faz | Tipo |
|---|---|---|---|---|
| S-01 | ADR-012, ADR-016, `specs/SECURITY.md` §1 (linha 18) e §4 | A função lê só `UUID`, `CPF` e `IS_ACTIVE` | Lê também `display_name`, `status` e `roles` e grava `name` no JWT | Δ-regra (PII a mais) |
| S-02 | ADR-012 | A função lê o banco do Registry | O data source procura o RDS `mekano-<env>` (RDS único do monólito) e a view só existe no monólito (V40); o Registry não tem a view | risco |
| S-03 | ADR-001 (fora do escopo) e `specs/ARCHITECTURE.md` §1 | Função externa, "fora do escopo" | Há código, CI e IaC da função em repositório do mesmo time; existe cópia em `mekano-shared-infra/lambdas/auth` | contexto mudou (revisar ADR) |
| S-04 | `specs/ARCHITECTURE.md` §9.2 item 2 e `specs/SECURITY.md` linha 15 | Claims do cliente "em aberto"; perfil `CLIENTE`, `clienteUuid`; `iss` esperado `mekano-api` | `iss`=`aud`=`mekano-api`, `sub`=UUID, `groups=["cliente"]`, sem `clienteUuid` | resposta à questão aberta |
| S-05 | RN-046, `specs/SECURITY.md` linha 16 | Emissor externo emite também o token de serviço | A função só emite token de cliente; nenhum emissor de token de equipe/serviço no repositório | lacuna |
| S-06 | `specs/SECURITY.md` linha 18 | Credencial somente leitura limitada a `clientes`, segredo no Secrets Manager | Credencial vem de GitHub Secrets e vai em texto para a configuração da Lambda; sem evidência de usuário read-only | risco |
| S-07 | README do próprio repo | `main -> prod`, deploy automático no push | Deploy só manual, ambiente `dev` fixo | doc interna divergente |

## 14. Contratos entre serviços
- **Oferece:** `POST /auth/token` ao gateway (K8s: `terraform/gateway/routes.tf`; shared-infra: `POST /api/auth/token`). O consumo do token pelos 5 serviços não está provado: nenhum dos 5 microsserviços foi relido nesta rodada; `specs/SECURITY.md` já registra que não validam hoje.
- **Espera:** a view `auth_customer_view` no banco do ambiente (README:134), rede privada na mesma VPC do RDS (deploy.yml:156-184) e a chave pública correspondente em quem valida (U-SLS-002).
