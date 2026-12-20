# Test Strategy — Mekano

> **Last updated:** 20/12/2026 (CR-008)
> **Derivado de:** REQUIREMENTS.md (RN-028, RN-050, RN-052 a RN-056, RN-062 a RN-064; CR-007, CR-008, ADR-019, ADR-020, ADR-021), specs/ACCEPTANCE_CRITERIA.md (64 RNs, cenários Given-When-Then), specs/ARCHITECTURE.md (§1, §6, §7), specs/SECURITY.md, specs/API_CONTRACTS.md, specs/ERROR_CATALOG.md, `analysis/RN-*/…Analise-Tecnica.md` (seção NFRs), `reverse/FASE4_LACUNAS.md` e `reverse/<BC>/`.
> **Convenção:** itens marcados **(proposto)** são escolha desta estratégia, não decisão do operador; itens marcados **LACUNA** não têm evidência nas fontes e não foram inventados.

---

## 0. Estado de partida e lacunas conhecidas

| # | Lacuna | Fonte | Consequência |
|---|---|---|---|
| L-01 | **Testes unitários não foram executados nem contados no reverse.** Existem diretórios `src/test` em todos os repositórios (OS: 13 arquivos `*Test.java`; Serverless: 4 arquivos), mas a cobertura real por serviço é desconhecida | `reverse/FASE4_LACUNAS.md` R8, U-F4-01; `reverse/OS-Service/COVERAGE.md` | A meta de 80% (RN-052) parte de um **baseline desconhecido**; medir antes de ligar o gate (§1.1) |
| L-02 | Gate de 80% só existe no OS (script Python sobre `jacoco-aggregate` no `ci.yml`); EXE, REG e SUP só enviam artefato JaCoCo; BIL não tem gate nem upload; nenhum `pom.xml` tem regra `check`/`minimum` | FASE4_LACUNAS §2 R9/R10 | RN-052 exige padronizar em todos |
| L-03 | ~~Mekano-Serverless: RN-052/RN-053 valem para a função de login?~~ **Resolvida pela CR-007:** valem. O `pom.xml` ainda não tem JaCoCo e o workflow não roda Sonar: ambos entram nas tasks da feature RN-052 e RN-053 | `reverse/Serverless/UNKNOWNS.md` U-SLS-007; REQUIREMENTS RN-052, RN-053 | Gate de 80% (JaCoCo) e SonarCloud no CI do Mekano-Serverless (§1.2, §4); baseline desconhecido (L-01) |
| L-04 | ~~**Repositório de observabilidade** (`Mekano-infrastructure-Observability`): o que medir como cobertura de 80%~~ **Resolvida pela CR-008 (RN-052):** o repositório é Terraform e configuração (Prometheus, Loki, Grafana, Alloy), sem código de aplicação, e **não tem gate de 80%**. O gate do CI é **`terraform validate`, verificação de formatação (`terraform fmt -check`), lint e SonarCloud**; a falha de qualquer um falha o CI | reverse/Observability; RN-052, RN-053, RN-056; `meetings/2026-12-19-12.md` | O gate de 80% **não se aplica** a esse repositório; §1.3 e §4 definem o CI. O SonarCloud segue valendo (RN-053). Ferramenta de lint (por exemplo `tflint`, `promtool check`): escolha da task **(proposto)** |
| L-05 | Smoke test pós-deploy da função de login só invoca CPF inválido e espera 400; não exercita banco nem emissão do token | `reverse/Serverless/CANDIDATES.md` CAND-SLS-017 | Smoke insuficiente; ver §1.2 |
| L-06 | ~~Autenticação da equipe e dos serviços na função de login (PEND-009)~~ **Resolvida pela CR-007:** equipe com usuário e senha cadastrados no Registry; serviços com identificador e segredo no Secrets Manager | REQUIREMENTS RN-063, PEND-009 | Testes da RN-063 definidos em §1.2 (contrato, 401 uniforme, hash da senha, segredo fora do repositório). Rotas e campos são **propostos** (`API_CONTRACTS.md` §10.2). **CR-008:** o administrador cadastra a equipe (`POST /usuarios-equipe`, proposto) e o primeiro administrador nasce do seed (ADR-003); testes em §1.2 |
| L-07 | ~~Rota pública do login e papel do `mekano-shared-infra`~~ **Resolvida pela CR-007:** a rota é `POST /auth/token` (ADR-020) e o `mekano-shared-infra` é só referência (ADR-019); cada serviço provisiona a sua infraestrutura | ARCHITECTURE §8, §9.1 itens 44 e 45 | Teste de gateway para `POST /auth/token`; testes de infraestrutura ficam em cada repositório de serviço (revisão do Terraform; sem dependência do shared-infra) |
| L-08 | Ferramentas de teste de integração (Testcontainers, RestAssured, DynamoDB Local/LocalStack) **não constam** das specs; só LocalStack, H2 (teste), Newman/Postman e Cucumber (RN-054) aparecem nas fontes | reverse (OS, EXE) | Escolhas marcadas **(proposto)** |
| L-09 | Meta de latência/desempenho: **nenhuma** spec define (56 de 64 análises registram "N/A") | analysis NFRs | Sem testes de carga/desempenho; registrado como lacuna, não inventado |
| L-10 | Contagem de aprovações e alvo de ref do ruleset da `main` (e proteção da `develop` do OS) desconhecidos | FASE4_LACUNAS U-F4-05 | Verificar antes de aplicar a RN-055 |
| L-11 | ~~Direção da prioridade manual 0–9 (RN-013) e `FINALIZACAO_SOLICITADA`/`FALHA_FINALIZACAO` na fila~~ **Resolvida pela CR-007:** 9 é a prioridade mais alta; os dois estados ficam fora da fila | ARCHITECTURE §9.1 item 46 | Os cenários da RN-013 do ACCEPTANCE_CRITERIA são testáveis (inclusive prioridade 9 antes da 0 e estados de finalização fora da fila) |
| L-12 | ~~**Novas (CR-007):** (a) perfis do cliente lidos do cadastro; (b) cobertura do repositório de observabilidade (L-04); (c) cadastro e manutenção dos usuários da equipe~~ **Resolvidas ou reduzidas pela CR-008:** (a) o perfil do cliente é só `cliente` (CHECK de valor único, sem API de alteração): testar `groups = ["cliente"]` e a recusa de qualquer outro valor; (b) resolvida (L-04); (c) o administrador cadastra e o primeiro administrador nasce do seed: testar o cadastro e o seed. **Seguem sem especificação:** troca e recuperação de senha, edição e inativação de usuários da equipe (`ARCHITECTURE.md` §9.2 item 18) | ARCHITECTURE §9.2 itens 12, 13, 14 e 18 | Testes de criação, de permissão e de duplicidade do usuário da equipe em §1.2; sem teste para troca de senha |
| L-13 | **Nova (CR-008, RN-064):** o contador de tentativas de login tem armazenamento **proposto** (DynamoDB `login_tentativas`) e interpretações a confirmar (contadores independentes, `429` ou `401`, serviço só por origem); o tempo de 15 minutos exige relógio injetável | ARCHITECTURE §9.2 item 17; `DATA_MODEL.md` §2.6 | Testes do bloqueio em §1.2 e no nível de integração com DynamoDB Local ou LocalStack **(proposto)**; ajustar se o operador mudar as interpretações |

## 1. Test Levels

Stack comum (ARCHITECTURE §1): Java 17, Quarkus, Maven multi-módulo hexagonal (`*-domain`, `*-application`, `*-infrastructure`, `*-rest`). Sem front-end (ADR-006): **E2E de interface não se aplica**; o E2E é por API e eventos.

### 1.1 Microsserviços (OS, Billing, Execution, Registry, Supplies)

| Level | Owner | Tool | Expected coverage | Observação |
|---|---|---|---|---|
| Unit (domínio e aplicação) | Dev | JUnit 5 e Mockito **(proposto: a stack Quarkus usa-os; confirmar no `pom.xml` de cada serviço)**; JaCoCo para medir | **≥ 80%** do serviço, gate no CI (RN-052) | Baseline desconhecido (L-01). Domínio sem dependência de infraestrutura (hexagonal), logo testável sem container |
| Integração (persistência, outbox, consumidores) | Dev | `@QuarkusTest`; PostgreSQL real (Testcontainers **proposto**; hoje o legado usa H2 em teste); LocalStack para SNS/SQS FIFO (já usado no OS e no Execution); no Execution, DynamoDB Local ou LocalStack **(proposto)** | Fluxos críticos: outbox transacional, consumidor idempotente (`processed_events`), DLQ, `FOR UPDATE SKIP LOCKED`, migrations Flyway | Reentrega do mesmo `eventId` (RN-007, RN-008, RN-047, RN-049) |
| API (contrato) | Dev | RestAssured **(proposto)** sobre `@QuarkusTest`, contra `API_CONTRACTS.md` e `ERROR_CATALOG.md`; coleções Postman/Newman já existentes (OS, Billing, Registry, Supplies) como regressão | **Todos os endpoints**: sucesso, 400, 401/403 por perfil, 404, 409, `problem+json` | Execution só tem `docs/postman/README.md` (sem coleção) |
| Contrato de eventos | Dev | Validação dos payloads contra `docs/events/schemas` (OS) e `API_CONTRACTS.md` §6 **(proposto)** | Todos os eventos publicados e consumidos (§4 de ARCHITECTURE) | Divergência C-04 (contrato de `PagamentoConfirmado`) deve virar teste |
| Comportamento (BDD) | Dev + Negócio | **Cucumber no Billing** (RN-054), cenários de `ACCEPTANCE_CRITERIA.md` | Fluxo de orçamento e pagamento: orçamento, aprovação/reprovação, expiração 72 h, adendo, pagamento (QR), webhook, estorno, entrega liberada (RN-016 a RN-027, RN-059) | Hoje só Gherkin em markdown (`docs/07-aceitacao-bdd.md`). Demais serviços: BDD **não exigido** pela RN-054 |
| Segurança (autorização) | Dev | Mesmo nível de API: matriz de perfis (SECURITY §2.2) | Todo endpoint protegido: sem token → 401; perfil errado → 403; cliente só vê a própria OS | Hoje nenhum endpoint está protegido (D-26) |
| E2E (fluxo entre serviços) | QA | Docker Compose + LocalStack com os 5 serviços **(proposto)**; Newman | Fluxo principal (REQUIREMENTS §7 itens 1–7), saga e compensações (§5.2, §5.3 de ARCHITECTURE): cancelamento em execução, recusa de reserva, falha de cobrança | LACUNA: nenhum ambiente E2E multi-serviço documentado |
| E2E de interface | — | **Não se aplica** (ADR-006) | — | — |
| Desempenho/carga | — | **Não definido** (L-09) | — | Sem meta nas specs |

### 1.2 Mekano-Serverless (função de login)

| Level | Owner | Tool | Expected coverage | Observação |
|---|---|---|---|---|
| Unit | Dev | JUnit 5 **(proposto)**; **JaCoCo a incluir** (hoje ausente) | **≥ 80%, gate no CI** (RN-052; vale para o Mekano-Serverless, CR-007) | 4 arquivos de teste hoje; baseline desconhecido (L-01) |
| Análise estática | Dev | **SonarCloud** com gate de qualidade, `SONAR_TOKEN` no repositório | Gate reprovado falha o CI (RN-053; vale para o Mekano-Serverless, CR-007) | Hoje o workflow não roda Sonar |
| Contrato do token | Dev | Teste da função com chave de teste | RN-062: EdDSA, `iss`=`aud`=`mekano-api`, `sub`=UUID, `name`, `groups` = `["cliente"]` (perfil único e não editável, CR-008), `jti`, 900 s; rota `POST /auth/token`; CPF inexistente e inativo com resposta idêntica e sem token; CPF com máscara; CPF ausente/inválido (400); corpo não JSON; credencial só `SELECT` em UUID, CPF, nome, status e perfil; nada sensível em log | Cenários em ACCEPTANCE_CRITERIA (RN-062) |
| Integração | Dev | PostgreSQL de teste com o esquema do Registry (inclui a coluna de perfil com CHECK de valor único e `usuarios_equipe`, **propostas**) **(proposto)** | Leitura do cadastro do Registry (ADR-012, ADR-018); leitura de `usuarios_equipe` com a mesma credencial somente leitura (exceção estendida, CR-008); a gravação do perfil diferente de `cliente` é recusada (RN-062) | Hoje a função aponta para a view do legado (D-61) |
| Smoke pós-deploy | Dev | Já existe (`deploy.yml`) | **Insuficiente (L-05)**: ampliar para CPF válido de seed → 200 e token validável **(proposto)** | Deploy manual, sempre em `dev` |
| Tokens de equipe e de serviço (RN-063) | Dev | Teste da função com chave de teste, hash de senha de teste e segredo de serviço de teste (Secrets Manager simulado, **proposto**) | Equipe: usuário e senha corretos → 200 com o perfil cadastrado; senha errada, usuário inexistente e inativo → 401 idêntico; só o hash da senha gravado. Serviço: identificador e segredo corretos → 200 com `service:<nome>`; inválidos → 401 idêntico; segredo e senha fora de log. Mesma chave e emissor do token de cliente (CR-007, L-06). **Cadastro (CR-008, Registry):** administrador cadastra (201, só hash), não administrador recebe 403 (ERR-081), usuário duplicado 409 (ERR-080), dados inválidos 400 (ERR-018); o seed cria o primeiro administrador | Rotas e campos **propostos** (`API_CONTRACTS.md` §4.11 e §10.2); cenários em ACCEPTANCE_CRITERIA (RN-063) |
| Limite de tentativas (RN-064) | Dev | Teste da função com relógio injetável e DynamoDB Local ou LocalStack **(proposto)** | 5 tentativas erradas do mesmo CPF, do mesmo usuário ou da mesma origem bloqueiam por 15 minutos (`429`, ERR-079, proposto); durante o bloqueio, a credencial correta também é recusada, sem consultar o Registry; após 15 minutos, volta a funcionar; login correto antes do limite zera o contador; CPF inexistente também conta; `400` de formato não conta; CPF e usuário só como hash na tabela e fora do log (CR-008, L-13) | Cenários em ACCEPTANCE_CRITERIA (RN-064) |

### 1.3 Repositório de observabilidade

| Level | Owner | Tool | Expected coverage | Observação |
|---|---|---|---|---|
| Validação estática (**gate do CI, CR-008**) | Dev/DevOps | `terraform validate`, `terraform fmt -check`, lint das configurações (`tflint` e `promtool check` para Prometheus, alertas e dashboards, **proposto**) | **Sem cobertura de 80%** (RN-052, CR-008): o CI falha se falhar a validação do Terraform, a formatação ou o lint | Sem código de aplicação; L-04 resolvida |
| Análise estática (**gate do CI**) | Dev | **SonarCloud** com gate de qualidade, `SONAR_TOKEN` no repositório | Gate reprovado falha o CI (RN-053, CR-007; faz parte do gate da RN-052 neste repositório, CR-008) | Independe de cobertura |
| Verificação de alvos | DevOps | Inspeção dos alvos do Prometheus e dos rótulos no Loki | Os **5 serviços** com alvo de métricas e logs com rótulo de serviço (RN-056, CR-006) | Hoje só o monólito é raspado |
| Alertas | DevOps | Teste manual/automatizado: desligar métricas de um serviço e ver o alerta | `noDataState` ≠ `OK`; alerta de falha definitiva (RN-048) | Cenários RN-056 em ACCEPTANCE_CRITERIA |
| Segurança de configuração | DevOps | Revisão do repositório e do ambiente | Senha do Grafana **em segredo fora do repositório**; **senha exposta trocada** (a antiga não é aceita); **acesso restrito**, sem exposição pública (RN-056, CR-008; SECURITY §6) | Aceite de padrões inseguros para esta pilha **não existe** (O-04): corrigir |
| Retenção | DevOps | Inspeção da configuração do Prometheus e do Loki | **7 dias** de retenção de métricas e logs (RN-056, CR-008) | Verificação da flag e do limite de armazenamento; sem teste automatizado |

## 2. Tools

| Purpose | Tool | Situação |
|---|---|---|
| Testes unitários e de integração | JUnit 5, `@QuarkusTest` | Proposto (confirmar nos `pom.xml`) |
| Dublês | Mockito | Proposto |
| Cobertura | **JaCoCo** (gate 80%, `check` com `minimum` no `pom.xml` ou etapa de CI) | Decidido (RN-052; ARCHITECTURE §1); mecanismo a padronizar (hoje: script Python no OS) |
| Qualidade estática | **SonarCloud** com gate de qualidade; `SONAR_TOKEN` por repositório | Decidido (RN-053; ARCHITECTURE §6). Quem provisiona o token: não registrado |
| BDD | **Cucumber** (JUnit) no Billing | Decidido (RN-054) |
| Contrato de API | Postman/Newman (existente), RestAssured | Newman existente; RestAssured proposto |
| Mensageria local | LocalStack (SNS/SQS FIFO), DynamoDB Local ou LocalStack no Execution | LocalStack existente; DynamoDB proposto |
| Banco em teste | Testcontainers PostgreSQL | Proposto (legado: H2) |
| Proteção da `main` | Ruleset do GitHub com `required_status_checks` e 1 aprovação; `CODEOWNERS` | Decidido (RN-055) |
| Segurança de dependências | OWASP dependency-check (existe no `pom.xml` do legado) | LACUNA: não há decisão de manter nos novos serviços |
| Observabilidade em teste | Inspeção de `/q/metrics`, logs JSON e `X-Correlation-Id` | RN-056 |

## 3. Test Data

| Source | Strategy |
|---|---|
| Dados fictícios (ADR-007: LGPD sem tratamento) | Massa fictícia versionada; sem dados reais |
| Seed e admin padrão (ADR-003) | Aceitos em todos os ambientes; usar o seed do Registry (`V5`) como base de cliente. **Telefone do seed V5:** número fictício a definir nos dados de teste (CR-007, PEND-013); **proposto:** `11999990001`, que a migration da RN-061 usa. O seed também precisa do perfil do cliente (`cliente`, proposto) |
| Banco por serviço (RN-051) | Cada serviço cria a própria massa; **sem acesso cruzado a bancos** nem FK entre serviços; referência por UUID |
| Eventos | Fixtures de eventos por tipo (envelope com `eventId`, `eventType`, `correlationId`) para testes de consumidor, reentrega e DLQ |
| Mercado Pago | Webhook simulado com assinatura válida e inválida; **sem chamada real** em CI (LACUNA: ambiente de sandbox não documentado) |
| Evolution API (WhatsApp) | Dublê/stub nos testes automatizados; em implantação, a Evolution API roda a partir do repositório do Billing (instância `mekano`, chave em segredo; ARCHITECTURE §6.2, CR-007) |
| Tempo (72 h, reenvio 1/5/15 min) | Relógio injetável (UTC) para não esperar prazos reais |
| Chaves JWT | Par Ed25519 **de teste**, nunca a chave de produção; a chave pública compartilhada é a validada pelos serviços (ARCHITECTURE §9.1 itens 43 e 50). Equipe: usuário e hash de senha **fictícios** de teste; serviço: identificador e segredo **de teste**, nunca os do Secrets Manager real |
| Migração de dados | Não há (ADR-005); serviços começam vazios |

## 4. CI/CD

| Pipeline | Trigger | Actions |
|---|---|---|
| CI por serviço (OS, Billing, Execution, Registry, Supplies) | PR para `main` (e push em `main`); **o CI do Billing hoje só roda em `pull_request`** e o do OS usa `develop` como branch padrão com CD em `main` (alinhar) | build, testes unitários e de integração, **JaCoCo com gate 80%** (RN-052), **SonarCloud com gate** (RN-053), Cucumber no Billing (RN-054); relatório ou badge de cobertura no README (RN-052) |
| Proteção da `main` | Configuração do repositório | PR obrigatório, CI verde (build, testes, cobertura e Sonar) e ≥ 1 aprovação (RN-055); `CODEOWNERS` |
| CD por serviço | Push em `main` | Imagem no GHCR, Terraform da aplicação, Kustomize/EKS (RN-050). Existe em OS e Billing; **a criar** em Execution, Registry e Supplies |
| CI da função de login (Mekano-Serverless) | PR; deploy manual (`workflow_dispatch`) em `dev` | `mvn verify`, `terraform fmt/validate`; **JaCoCo com gate de 80% e SonarCloud com gate** (RN-052, RN-053, CR-007); cobertura no README |
| CI do repositório de observabilidade | Deploy manual hoje | **`terraform validate`, `terraform fmt -check`, lint e SonarCloud com gate** (RN-052 e RN-053, CR-008); **sem gate de 80%**. **LACUNA:** nenhum pipeline de validação documentado hoje |
| Rede e cluster compartilhados (repositório da OS) | CI e CD da OS | O Terraform da OS cria a rede e o cluster (ADR-021, CR-008); os outros 4 serviços fazem deploy nele com namespace, banco e pipeline próprios; o deploy deles depende do cluster existir (ordem: OS primeiro) |
| Infraestrutura compartilhada (`mekano-shared-infra`) | — | **Só referência e histórico** (ADR-019); sem pipeline. Cada serviço valida e implanta a sua própria infraestrutura de aplicação (RN-050) |

Este documento **não inventa** pipelines além dos acima; os "a criar" vêm de RN-050 e RN-052 a RN-055.

## 5. NFRs per feature (herdados das análises — IMP-016)

As 64 análises têm a seção `## NFRs`, mas **a maior parte é padronizada por tipo de feature**. Consolidado (contagem de análises; a lista por RN está em cada `RN-NNN — Analise-Tecnica.md`):

| Categoria | Requisito mensurável | Nº de análises | Nível de teste que cobre |
|---|---|---|---|
| Segurança | Endpoint exige JWT e perfil conforme a matriz (401/403) | 29 | API (contrato por perfil, SECURITY §2.2) |
| Segurança | Permissão IAM mínima por serviço na mensageria | 25 | Revisão do Terraform/IRSA (não é teste automatizado; **LACUNA**: sem ferramenta definida, p.ex. lint de IaC) |
| Segurança | Segredos só em GitHub Secrets/Secrets Manager | 6 (RN-050 a RN-055) | Revisão do workflow e do repositório |
| Confiabilidade | Conflito de estado devolve 409 em `problem+json` (ADR-004) | 29 | Integração/API |
| Confiabilidade | Entrega at-least-once; consumo idempotente por `eventId` na mesma transação | 25 | Integração (reentrega do mesmo `eventId`) |
| Confiabilidade | Pipeline falha (build vermelho) quando o requisito não é atendido | 6 | Execução do workflow em PR de teste |
| Confiabilidade | Ausência de dados dispara alerta (`noDataState` ≠ `OK`) | 1 (RN-056) | Teste de alerta (§1.3) |
| Confiabilidade | Falta de configuração do banco devolve `500 INTERNAL_ERROR` sem vazar detalhe | 1 (RN-062) | Teste da função sem configuração |
| Observabilidade | Log JSON com `X-Correlation-Id` e métricas em `/q/metrics` | 29 | Inspeção de log e de `/q/metrics` em teste |
| Observabilidade | Falha definitiva gera alerta e métrica (RN-048) | 25 | Integração (outbox `FAILED`/DLQ) e inspeção de log |
| Observabilidade | Resultado do pipeline visível no PR | 6 | Inspeção do PR |
| Observabilidade | Os 5 serviços com alvo de métricas e logs com rótulo; painéis e alertas por serviço | 1 (RN-056) | Inspeção dos alvos do Prometheus, do Loki e do Grafana |
| Segurança (login) | Token de 900 s; resposta idêntica para CPF inexistente e inativo; CPF, token e chave fora dos logs; credencial do banco só `SELECT` em UUID, CPF, nome, status e perfil; **bloqueio de 15 minutos após 5 tentativas erradas por CPF ou usuário e por origem** (RN-064, CR-008) | 2 (RN-062, RN-064) | Contrato da função; teste do bloqueio com relógio injetável; inspeção de logs; revisão das permissões do banco |
| Segurança (tokens de serviço) | Mesma chave e emissor do token de cliente; token de serviço com perfil `service:<nome>` aceito só pelo papel correspondente | 1 (RN-063) | Validação com a chave pública nos serviços; autenticação da equipe (usuário e senha no Registry) e do serviço (identificador e segredo no Secrets Manager) testada na função (§1.2, CR-007) |
| Segurança (Grafana) | Senha em segredo fora do repositório; senha exposta trocada; acesso restrito; retenção de 7 dias no Prometheus e no Loki (CR-008) | 1 (RN-056) | Revisão do repositório e do ambiente de observabilidade |
| Desempenho | N/A — as specs não definem meta de latência | 64 (56 "N/A — as specs não definem…" + 8 "N/A") | **Nenhum** (L-09) |
| Escalabilidade | N/A | 64 | **Nenhum** |

## 6. Rastreio das RNs de qualidade

| RN | Requisito | Onde vira teste ou gate | Estado atual |
|---|---|---|---|
| RN-052 | Cobertura ≥ 80%, CI falha abaixo, evidência no README; **vale também para o Mekano-Serverless** (CR-007); **no repositório de observabilidade o gate é `terraform validate`, formatação, lint e Sonar, sem 80%** (CR-008) | JaCoCo com gate no CI de todos os serviços e do Mekano-Serverless; relatório/badge no README. **Observabilidade:** `terraform validate`, `terraform fmt -check`, lint e Sonar (§1.3, §4; L-04 resolvida) | Só no OS; sem evidência versionada em nenhum |
| RN-053 | SonarCloud com gate no CI de todo microsserviço, do Mekano-Serverless e do repositório de observabilidade (CR-007) | Etapa `sonar` e `SONAR_TOKEN` por repositório | Ausente (workflow do legado em `.json`, inoperante) |
| RN-054 | BDD executável no fluxo de orçamento e pagamento do Billing | Cucumber no Billing (§1.1) | Ausente (Gherkin só em markdown) |
| RN-055 | `main` com PR, CI verde e ≥ 1 aprovação | Ruleset com `required_status_checks`; `CODEOWNERS` | Ruleset sem checks obrigatórios |
| RN-056 | Métricas, logs JSON, correlation id; pilha monitora os 5 serviços; **senha do Grafana em segredo, senha exposta trocada, acesso restrito e retenção de 7 dias** (CR-008) | §1.3 e NFRs de observabilidade e de segurança (Grafana) | Pilha raspa só o monólito; Grafana público com senha padrão versionada; sem retenção definida |
| RN-062 | Perfil do cliente só `cliente`, valor único e não editável (CR-008) | §1.2 (contrato do token e integração com o CHECK da coluna) | Sem teste hoje |
| RN-063 | Equipe cadastrada pelo administrador, primeiro administrador no seed, login lê `usuarios_equipe` (CR-008) | §1.2 (tokens de equipe e cadastro) | Sem teste hoje |
| RN-064 | 5 tentativas erradas bloqueiam por 15 minutos, por CPF ou usuário e por origem (CR-008) | §1.2 (limite de tentativas), L-13 | Sem teste hoje (hoje a função não limita) |
| RN-028 | A Evolution API usa schema próprio no banco do Billing (CR-008) | Revisão do Terraform e do manifesto do Billing (schema isolado, segredo em Secrets Manager ou Secret K8s); sem teste automatizado | Hoje usa o RDS do monólito (repositório K8s arquivado) |
| RN-050 | Rede e cluster criados pela OS; os outros 4 serviços fazem deploy nele (ADR-021, CR-008) | §4 (CI/CD); revisão do Terraform de cada repositório e deploy em namespace próprio | Sem rede nem cluster compartilhado hoje |
