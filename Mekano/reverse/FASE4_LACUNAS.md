# FASE4_LACUNAS — Varredura complementar do enunciado da Fase 4 (Tech Challenge)

Data: 2026-12-18. Somente leitura nos repos (git grep/ls-tree/show + `gh api` GET). Nenhum RN criado.
Hashes congelados: API legado `96d66e5`, OS `b368afb` (develop), Billing `0e34086`, Execution `45230a7`, Registry `2305a99`, Supplies `1b286b3`.
Legenda: ATENDIDO / PARCIAL / AUSENTE / UNKNOWN. Abreviações: API = Mekano-API (legado, referência), OS, BIL, EXE, REG, SUP.

## 1. Matriz requisito x repo

| Requisito | OS | BIL | EXE | REG | SUP | Observação |
|---|---|---|---|---|---|---|
| R1 Banco SQL | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | PostgreSQL em todos |
| R2 Banco NoSQL (>=1) | AUSENTE | AUSENTE | AUSENTE | AUSENTE | AUSENTE | Nenhum Dynamo/Mongo/Redis em uso |
| R3 Banco próprio por serviço, sem acesso cruzado | ATENDIDO | ATENDIDO | PARCIAL | ATENDIDO | ATENDIDO | EXE sem terraform de banco (só compose) |
| R4 REST síncrono | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | |
| R5 Mensageria assíncrona | ATENDIDO | PARCIAL | ATENDIDO | AUSENTE | AUSENTE | REG/SUP declaram "sem broker" |
| R6 Saga com compensação | PARCIAL | AUSENTE | PARCIAL | AUSENTE | AUSENTE | Não há saga nomeada; só outbox + rollback local |
| R7 Justificativa do Saga no README | AUSENTE | AUSENTE | AUSENTE | AUSENTE | AUSENTE | |
| R8 Testes unitários | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | Não executados nesta varredura; existem diretórios `src/test` (ver U-F4-01) |
| R9 BDD em fluxo completo | AUSENTE | PARCIAL | AUSENTE | AUSENTE | AUSENTE | BIL tem Gherkin só em markdown |
| R10 Cobertura >=80% imposta | ATENDIDO | PARCIAL | PARCIAL | PARCIAL | PARCIAL | Só OS tem gate; os demais só geram/upload JaCoCo |
| R11 SonarQube/similar no CI | AUSENTE | AUSENTE | AUSENTE | AUSENTE | AUSENTE | API tem workflow Sonar mas em arquivo `.json` |
| R12 CI independente por serviço | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | BIL: CI só em pull_request |
| R13 CD com deploy Kubernetes | ATENDIDO | ATENDIDO | AUSENTE | PARCIAL | PARCIAL | OS/BIL: cd.yml + k8s/. REG/SUP: só terraform app/db, sem manifests nem deploy |
| R14 Proteção de main (PR + checagens) | PARCIAL | PARCIAL | PARCIAL | PARCIAL | PARCIAL | Ruleset exige PR; sem required_status_checks |
| R15 Observabilidade Fase 3 (Datadog/NR, logs JSON, correlação, dashboards, alertas) | PARCIAL | AUSENTE | AUSENTE | AUSENTE | PARCIAL | Ver seção 3 |
| R16 README | PARCIAL | PARCIAL | ATENDIDO | ATENDIDO | ATENDIDO | Sem seção de Saga em nenhum |
| R17 Swagger/OpenAPI | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | smallrye-openapi |
| R18 Postman | ATENDIDO | ATENDIDO | PARCIAL | ATENDIDO | ATENDIDO | EXE só tem `docs/postman/README.md` |
| R19 Doc de arquitetura do serviço | PARCIAL | ATENDIDO | ATENDIDO | ATENDIDO | ATENDIDO | OS sem `01-arquitetura`, tem PLANO_MICROSERVICO/API_E_EVENTOS |
| R20 Evidência de cobertura entregável | AUSENTE | AUSENTE | AUSENTE | AUSENTE | AUSENTE | Só artifact efêmero de CI |
| R21 Diagrama geral | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | Nos micros não; API legado tem diagramas AWS (README.md:258) — ver U-F4-04 |

## 2. Evidências por requisito

### R1/R2 Bancos
- OS: `os-infrastructure/pom.xml:32,40` (hibernate-orm-panache, jdbc-postgresql), `os-rest/src/main/resources/datasource-config.yml:8` @b368afb.
- BIL: `billing-infrastructure/pom.xml:29,33`; `billing-rest/src/main/resources/application.properties:16-17` @0e34086.
- EXE: `execution-infrastructure/pom.xml:35,43`; `execution-rest/src/main/resources/application.properties:7` @45230a7.
- REG: `registry-infrastructure/pom.xml:31,39`; `docker-compose.yml:32` @2305a99.
- SUP: `supplies-infrastructure/pom.xml:30,34`; `supplies-rest/src/main/resources/application.properties:15` @1b286b3.
- H2 só como dependência de teste. NoSQL: git grep por dynamodb/mongo/redis em pom/properties/tf dos 5 micros = zero hits. DynamoDB aparece apenas como lock do backend Terraform do legado (`Mekano-API/.github/workflows/cd.yml:111-138`), e `CACHE_REDIS_ENABLED="false"` (cd.yml:454) @96d66e5.
- Bancos próprios: `terraform/database/rds.tf` em OS, BIL, REG, SUP; EXE não tem diretório `terraform/` @45230a7.

### R5/R6/R7 Mensageria e Saga
- OS: SNS/SQS via `os-infrastructure/pom.xml:78-85`; outbox `OutboxEventEntity.java`, consumidor `OsInboundSqsConsumer.java`; outbox relay documentado `docs/API_E_EVENTOS.md:904-911`. Compensação síncrona: "Falha de estoque → 409 e rollback" (`docs/API_E_EVENTOS.md:146-147`); plano cita "outbox + idempotência + compensações" (`docs/PLANO_MICROSERVICO.md:120`) @b368afb.
- BIL: fila SQS FIFO + DLQ (`terraform/app/messaging.tf:2-14`); outbox em testes (`docs/04-testes-e-qualidade.md:9`) @0e34086. Sem `pom` de SQS/SNS no grep (publicação provável por outro mecanismo — ver U-F4-02).
- EXE: `execution-infrastructure/pom.xml:67` (SQS); `OutboxRelayService.java`; `docs/events/README.md:8-36` SNS FIFO/SQS FIFO; `docs/integracoes/SuppliesService.md:63` "O Execution não tenta compensar estoque. A compensação é responsabilidade do OS/Supplies" @45230a7.
- REG: `docs/01-arquitetura.md:150` "Sem broker, sem eventos, sem saga." @2305a99.
- SUP: `docs/01-arquitetura.md:121` "Sem broker, sem eventos, sem saga."; `README.md:67` estorno local @1b286b3.
- git grep "saga" em *.md: só os dois "sem saga" (REG/SUP) e ADR-004 do legado. Nenhum README tem seção de justificativa de Saga.

### R9/R10 BDD e cobertura
- `.feature`/Cucumber: nenhum arquivo nem dependência nos 6 repos. BIL tem cenários Gherkin em `docs/07-aceitacao-bdd.md:1-30` ("base para ... futura automação (T8)") @0e34086.
- JaCoCo plugin: API (`mekano-*/pom.xml`), OS (`os-application/pom.xml:72`), EXE/REG/SUP (`pom.xml:133-144` raiz). Gate 80%: apenas OS em `.github/workflows/ci.yml:27-37` (script Python sobre jacoco-aggregate) @b368afb. Sem regra `check`/`<minimum>` em nenhum pom (`pom.xml:166` do legado é OWASP dependency-check, não JaCoCo).
- EXE/REG/SUP: só upload de artifact JaCoCo (`ci.yml:38-43`, `:36-40`, `:45-50`). BIL: `ci.yml:56` roda `./mvnw verify` sem gate nem upload JaCoCo no grep.

### R11 Qualidade estática
- Legado: `.github/workflows/sonar.json:14-43` (SonarQube via sonar-maven-plugin, projectKey mekano-api) — extensão `.json` não é executada pelo GitHub Actions; OWASP dependency-check no `pom.xml:150-170` @96d66e5.
- REG: `.mvn/sonar-local.config` (uso local) @2305a99.
- OS/BIL/EXE/SUP: nenhum Sonar/CodeQL/Checkstyle/SpotBugs/PMD em `.github` ou `pom.xml`.

### R12/R13 CI/CD
- OS: `ci.yml` (push main; PR main/develop), `cd.yml` (build-and-push GHCR `:58`, infra-app Terraform SNS/SQS/IRSA `:99-108`, `deploy-k8s` EKS `:118-139`), `infra-database.yml`, `k8s/base/*` + `k8s/overlays/prod` @b368afb. Nota: branch padrão é `develop` e CD dispara em push `main`.
- BIL: `cd.yml` idêntico em estrutura (`:58`, `:99-105`, `:118-135`), `k8s/base/*`; `ci.yml:4` só `pull_request` @0e34086.
- EXE: apenas `ci.yml`; sem cd, sem k8s, sem terraform @45230a7.
- REG/SUP: `ci.yml`, `infra-app.yml` e `infra-database.yml` (Terraform; SUP preflight EKS `infra-app.yml:76-82`); sem `cd.yml` de imagem/deploy e sem `k8s/` @2305a99 / @1b286b3.
- Legado: `cd.yml` com Terraform EKS/RDS e deploy; k8s em repo externo (`cd.yml:4-5`) @96d66e5.

### R14 Proteção de branch (gh api, leitura)
- Legado: branch protection main = 1 aprovação, `dismiss_stale_reviews:true`, `enforce_admins:false`; 3 rulesets ativos (develop, principal, release), com `pull_request` + `required_status_checks` nos dois primeiros.
- 5 micros: `branches/main/protection` = 404 (sem branch protection clássica), mas ruleset ativo `protect-branch-main` com regras `deletion`, `non_fast_forward`, `required_linear_history` e `pull_request`. NÃO há regra `required_status_checks`. Contagem de aprovações e alvo de ref (inclusive `develop` do OS) = UNKNOWN (truncado/não conferido).
- Nenhum CODEOWNERS, PR template ou doc de proteção nos repos (`git ls-tree` sem hits).

### R15 Observabilidade
- Datadog/New Relic/OpenTelemetry: zero hits em todos os 6 repos.
- Métricas Prometheus: OS (`os-rest/pom.xml:72`, `k8s/base/deployment.yaml:15-17`), EXE (`execution-rest/pom.xml:63`, `application.properties:57`), REG (`registry-rest/pom.xml:63`, `application.properties:26`), SUP (`supplies-rest/pom.xml:47`, `application.properties:40`). BIL: sem micrometer.
- Logs JSON: API (`mekano-rest/.../application.properties:22-26`), OS (`logging-config.yml:5,14`), SUP só em prod (`application.properties:43-46`). BIL/EXE/REG: não configurado.
- Correlation id: apenas API (`CorrelationIdRequestFilter.java:31`). BIL só lê `x-request-id` do webhook (`MercadoPagoWebhookResource.java:62`).
- Dashboards/alertas: API (`infra_metrics_monitoring/grafana/dashboards/*.json`, `provisioning/alerts/alerting.yml`; Prometheus+Loki+Grafana+Alloy, `README.md:28`). Stack central citada em repo externo `Mekano-Infrastructure-Observability` (`README.md:347`) — ver U-F4-03.

### R16-R19 Documentação
- README: API (diagramas AWS `README.md:258-266`), OS (`README.md:1-75`, sem arquitetura), BIL (`README.md:7-119`), EXE/REG/SUP (README numerado com seção Arquitetura `EXE:65`, `REG:61`, `SUP:98`). Nenhum com seção de Saga.
- Swagger: `quarkus-smallrye-openapi` em OS (`os-rest/pom.xml:47`), BIL (`:42`), EXE (`:47`), REG (`:47`), SUP (`:39`), API (`mekano-rest/pom.xml:52`).
- Postman: OS `newman/Mekano_OS_Service.postman_collection.json`; BIL `docs/postman/*.json` (3); REG `docs/postman/Mekano-Registry...json`; SUP `docs/postman/Mekano-Supplies...json`; EXE só `docs/postman/README.md`.
- Docs de arquitetura por serviço: BIL/EXE/REG/SUP `docs/01-arquitetura.md` + ADRs (EXE ADR-001..008, REG/SUP ADR-001..005/6); OS `docs/PLANO_MICROSERVICO.md`, `docs/API_E_EVENTOS.md`, `docs/events/schemas/*.json`.

## 3. Resumo de lacunas (priorizadas)

1. **NoSQL ausente** (R2) — requisito eliminatório; nenhum serviço usa. (PEND-F4-01)
2. **Saga não implementada nem documentada** (R6/R7) — só outbox, idempotência e rollback local; README sem justificativa. (PEND-F4-02)
3. **BDD executável ausente** (R9) — só Gherkin em markdown no BIL. (PEND-F4-03)
4. **Cobertura 80% só imposta no OS** (R10); sem evidência versionada (R20). (PEND-F4-04)
5. **Sem SonarQube/similar em CI** de nenhum micro (R11); legado tem workflow `.json` inoperante. (PEND-F4-05)
6. **CD/k8s ausente em EXE, REG, SUP** (R13); EXE também sem Terraform de banco (R3). (PEND-F4-06)
7. **Proteção de branch sem checagens obrigatórias** nos 5 micros (R14); sem CODEOWNERS. (PEND-F4-07)
8. **Observabilidade da Fase 3 não replicada**: sem Datadog/New Relic, sem correlation id, logs JSON incompletos, sem dashboards/alertas por serviço (R15). (PEND-F4-08)
9. Menores: BIL sem Prometheus e CI só em PR; Postman do EXE ausente; OS sem doc `01-arquitetura`; branch padrão `develop` do OS vs CD em `main`; BIL sem mensageria evidenciada em pom.

## 4. UNKNOWNs
- U-F4-01: testes unitários não executados/contados nesta varredura; resultado real de cobertura por serviço desconhecido.
- U-F4-02: mecanismo de publicação/consumo SNS/SQS do BIL (sem dependência SQS/SNS encontrada no grep de pom).
- U-F4-03: conteúdo dos repos externos `Mekano-Infrastructure-Observability`, `Mekano-Infrastructure-K8s`, `mekano-shared-infra` (fora do escopo).
- U-F4-04: diagrama geral da arquitetura de microsserviços (provável repo/doc do produto, não conferido nos micros).
- U-F4-05: contagem de aprovações e alvo de ref dos rulesets dos micros; proteção da `develop` do OS.
- U-F4-06: se o Sonar do legado roda via outro mecanismo (secrets/SonarCloud externo).

## 5. Perguntas de decisão ao operador
- PEND-F4-01: Qual serviço receberá o NoSQL e qual tecnologia (ex.: DynamoDB para o histórico de execução/eventos do EXE ou catálogo do REG)?
- PEND-F4-02: Saga coreografada (eventos SNS/SQS já existentes) ou orquestrada? Qual fluxo (OS -> Billing -> Supplies -> Execution) e quais compensações?
- PEND-F4-03: Qual fluxo completo terá BDD executável (Cucumber) e em qual repo?
- PEND-F4-04: Padronizar gate JaCoCo 80% nos 4 micros restantes e versionar evidência (badge/relatório)?
- PEND-F4-05: Qual ferramenta de qualidade (SonarCloud/SonarQube) e quem provisiona o `SONAR_TOKEN`?
- PEND-F4-06: Criar cd.yml + k8s/ para EXE, REG e SUP (e Terraform de banco do EXE)?
- PEND-F4-07: Adicionar required_status_checks, CODEOWNERS e número mínimo de aprovações nos micros?
- PEND-F4-08: Aceitar Prometheus/Grafana/Loki como "similar" a Datadog/New Relic, ou migrar? Replicar correlation id e logs JSON nos micros?
