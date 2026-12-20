---
project: Mekano
module: handover-log
audience: [gestao]
status: draft
---

# Handover Log — Mekano

## Handover — 20/12/2026 (fechamento do ciclo documental, após a CR-008; passagem para o `gm-dev`)

**Module:** Mekano (5 microsserviços + função de login + pilha de observabilidade)
**Verdict:** IN PROGRESS (documentação fechada e consistente; implementação não iniciada; pronto para o `gm-dev` começar pela OS)
**Justification:**
- As **14 PENDs estão resolvidas** (nenhuma aberta) e nenhuma task está bloqueada por PEND; o veredito não é BLOCKED.
- Charter em **rascunho** (não confirmado, por decisão do operador); as 64 RNs e as 64 features estão `draft`.
- Nenhum repositório de código foi alterado; a implementação não começou (não é COMPLETED).
- Cadeia técnica completa: `golmet validate` 0 erro e 0 aviso; `quality/PROPAGATION_STATUS.md` criado, sem pendência nas 8 CRs; VALIDATION_REPORT ⚠️ aprovado com reservas.
- Restam **3 lacunas de decisão da CR-008** (ARCHITECTURE §9.2 itens 17 a 19) e nomes **"propostos"**, sem PEND própria.

### 1. Estado e números

| Item | Valor |
|---|---|
| RNs | 64 (RN-001 a RN-064, sem lacuna), todas `draft` |
| CRs | 8 (CR-001 a CR-008), todas `approved`; nenhuma `implemented` |
| ADRs | 21 (ADR-001 substituída pela 017; ADR-015 pela 016; ADR-018 ampliada pela 012 e ajustada pela 020; ADR-019 ajustada pela 021) |
| Features | 64 (`delivery/fase-4/`, todas `status: draft`, `autonomy: review-each-task`) |
| Tasks | 270: OS 61, Billing 66, Supplies 49, Registry 37, Execution 32, Mekano-Serverless 18, Observabilidade 7 |
| Análises | 64 pastas em `analysis/` (Analise-Funcional e Analise-Tecnica) |
| PENDs | 14: **todas resolvidas** |
| Specs | `specs/`: DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA (UI_SPEC não se aplica: ADR-006) |
| Qualidade | TRACEABILITY (RN-001 a RN-064), TEST_STRATEGY (L-01 a L-13), DEFINITION_OF_DONE, VALIDATION_REPORT, PROPAGATION_STATUS (novo), CONFIDENCE_REPORT (sem calibração) |
| Reverse | 11 BCs, 455 candidatos `pending`, `reverse-index.md` e COVERAGE por BC |

### Decisões recentes (ADR-017 a ADR-021)

| ADR | Decisão |
|---|---|
| ADR-017 | Login por CPF e emissão de tokens estão **no escopo** (substitui a ADR-001); canônico é o Mekano-Serverless |
| ADR-018 | Cliente lido direto do banco do Registry com credencial somente leitura (amplia a ADR-012) |
| ADR-019 | `mekano-shared-infra`, K8s e Database (arquivados) só como referência; cada serviço provisiona a sua infraestrutura (ajustada pela ADR-021) |
| ADR-020 | Claims e perfis do token (ajustada pela CR-008: o perfil do cliente é só `cliente`, não editável) |
| ADR-021 | **Rede e cluster compartilhados, criados só pelo repositório da OS**; Billing, Execution, Registry e Supplies fazem deploy nele com namespace, banco e pipeline próprios |

Outras decisões da CR-008: administrador cadastra a equipe e o primeiro administrador vem do seed (RN-063); gate da observabilidade sem 80% (RN-052); Grafana com senha em segredo, senha exposta trocada, acesso restrito e retenção de 7 dias (RN-056); Evolution API com schema próprio no banco do Billing (RN-028); **nova RN-064**: 5 tentativas erradas bloqueiam por 15 minutos por CPF ou usuário e por origem.

### 2. Guia de leitura (ordem)

1. `PROJECT_CHARTER.md` — escopo, repositórios e HEADs congelados (§1.1)
2. `REQUIREMENTS.md` — §5 (RNs) e §11 (PENDs)
3. `specs/ARCHITECTURE.md` — **§8 (divergências código × alvo)** e §9.2 (pontos em aberto)
4. `specs/API_CONTRACTS.md`, `specs/DATA_MODEL.md`, `specs/ERROR_CATALOG.md`, `specs/SECURITY.md`
5. `quality/TEST_STRATEGY.md` e `quality/DEFINITION_OF_DONE.md`
6. `delivery/fase-4/RN-NNN — … — Feature.md` (a RN que for implementar) e `reverse/DIVERGENCIAS_CONSOLIDADO.md`

### 3. Pontos abertos e bloqueios

Nenhuma PEND aberta e nenhuma task bloqueada por PEND. Resta o que está **proposto** e precisa de confirmação do operador (o `gm-dev` não decide; registrar como PEND/CR via `gm-req`):

| Item | Efeito | Tasks atingidas |
|---|---|---|
| **RN-064, interpretações** (ARCHITECTURE §9.2 item 17): contadores independentes por CPF/usuário e por origem; resposta `429` + `Retry-After` (ERR-079) ou `401` uniforme; login de serviço só por origem; contador em DynamoDB `login_tentativas` da função; origem = IP do gateway | Contrato público do bloqueio e tabela do contador | RN-064-1 a RN-064-6 (Serverless) |
| **Manutenção de usuários da equipe** (item 18): troca e recuperação de senha, edição, inativação e listagem não foram decididas | Equipe não consegue trocar a senha nem ser desligada pela API | RN-063-6 e RN-063-7 (só cadastro e seed) |
| **Dependência da rede e do cluster da OS** (item 19): a função de login (acesso ao RDS do Registry) e a pilha de observabilidade dependem da rede e do cluster criados pela OS? Interpretação: sim | Ordem de implantação e Terraform do Serverless e da Observabilidade | RN-050-13 a 17, RN-056, RN-062-2, RN-064-2 |
| Nomes e rotas **"propostos"**: `POST /usuarios-equipe`, `POST /auth/token/equipe` e `/servico`, ERR-018, ERR-079, ERR-080, ERR-081, schema `evolution_api`, tabela `usuarios_equipe`, coluna `clientes.PERFIS` e os já listados na §4 item 8 | Não virar contrato público sem confirmação | RN-062, RN-063, RN-064, RN-028 |
| Mecanismo de restrição de acesso ao Grafana (rede privada ou usuários nomeados), forma de publicar as saídas da rede e do cluster da OS para os outros serviços, nome do segredo e do HMAC | Detalhe de implementação, decidido na task | RN-056-16, RN-050-13 |
| O texto de `REQUIREMENTS.md` ainda pode conter menções do tempo da ADR-001; corrigir com `gm-requirements`, não no código | Informativo | — |

### 4. Riscos

1. **Cobertura real desconhecida** (testes unitários não contados; só o OS tem gate de 80%): ligar o gate em Billing, Execution, Registry, Supplies e Mekano-Serverless pode **quebrar o CI** de imediato. Medir antes (TEST_STRATEGY L-01). A observabilidade **não** tem gate de 80% (CR-008).
2. **A OS é caminho crítico da infraestrutura:** rede e cluster só nascem no repositório da OS (ADR-021); atraso ou erro nela bloqueia o deploy dos outros quatro serviços.
3. **Execution sem infraestrutura** em qualquer repositório e com banco ainda **PostgreSQL** no código (alvo DynamoDB, ADR-009): maior mudança estrutural.
4. **Saga hoje incompleta**: o Billing não publica eventos (sem relay do outbox), a OS descarta `ExecucaoFinalizada`, não há compensação por `CobrancaFalhou`. O fluxo de ponta a ponta não funciona no HEAD.
5. **Segurança**: nenhum endpoint protegido hoje; `GET /os/{id}/status` público; credencial do banco do login em texto na configuração da Lambda; **Grafana público com senha padrão versionada (a senha deve ser trocada, RN-056-16)**; usuários da equipe e senhas só existem no papel.
6. **Efeitos colaterais do limite de login (RN-064):** vários clientes atrás do mesmo NAT compartilham a origem; um terceiro pode bloquear o CPF de um cliente por 15 minutos; os serviços saindo do mesmo IP do cluster podem se bloquear (SECURITY §1.4 e §6).
7. **Branch padrão do OS é `develop` e o CD dispara em `main`**; CI do Billing só em `pull_request`.
8. Nomes **"propostos"** (eventos `ReservaPecasSolicitada`, `ReservaPecasRecusada`, `RefazerOrcamentoSolicitado`, `CobrancaFalhou`, campo `entregaLiberada`, `os_itens.ORCAMENTO_ORIGEM_UUID`, `avisos_whatsapp` e os da §3) precisam de confirmação antes de virar contrato público.

### 5. Divergências código × alvo mais graves (ARCHITECTURE §8; catálogo completo em `reverse/DIVERGENCIAS_CONSOLIDADO.md`)

1. Finalização: a OS descarta `ExecucaoFinalizada`; sem baixa de peças nem cobrança (D-05, C-08).
2. Billing não publica eventos (sem relay) e não consome os da OS; contratos de `PagamentoConfirmado` divergentes (C-04, C-05).
3. Falha de cobrança não reverte a OS; falta `CobrancaFalhou` e a compensação (D-05, D-11).
4. Expiração de 72 h sem job (`EXPIRADO` inalcançável) (D-07).
5. Cancelamento em execução proibido (422) no código; o alvo permite com compensação (D-01); `CANCELADA → ENTREGUE` hoje proibido (D-02).
6. Reserva sem saldo: Supplies aceita sem requisição; alvo guarda reserva pendente e abre requisição, agora por evento (D-13, D-14).
7. Autorização inexistente e sem token de serviço (D-26, C-12).
8. Banco do Execution (PostgreSQL × DynamoDB) e infra do Execution inexistente (D-65, D-66; RN-051).
9. Código HTTP: 422 em OS, Execution e Billing; alvo 409 (ADR-004).
10. Login: lê a view do monólito e o RDS do legado (D-61); só emite token de cliente (D-64); sem limite de tentativas (RN-064) e sem token de equipe/serviço.
11. Notificações: nenhum serviço envia WhatsApp hoje (D-27).
12. Observabilidade raspa só o monólito; alertas com `noDataState: OK` (D-67).
13. Cliente PJ/CNPJ presente no código; o alvo é só CPF (ADR-016, D-25).

### 6. Ordem sugerida de implementação por serviço

Premissa (ADR-021): **a OS cria a rede e o cluster; os demais serviços fazem deploy nele e dependem dessa task para sair do ambiente local**. Código e testes podem andar em paralelo; o deploy segue a ordem abaixo.

1. **OS** — primeiro a infraestrutura: **RN-050-13 (rede e cluster compartilhados)**; depois o núcleo: transições e histórico, consumidores de eventos, publicação de `OSFinalizada`/`OSCancelada`/`ReservaPecasSolicitada`, cancelamento em execução e compensações, 409 (ADR-004).
2. **Registry** — base dos cadastros (CPF só, perfil `cliente` fixo RN-062, telefone obrigatório RN-061, validações RN-058, exclusão com checagem de OS RN-031, tabela `usuarios_equipe` com seed e `POST /usuarios-equipe` RN-063, usuário somente leitura RN-051); deploy no cluster da OS (RN-050-16).
3. **Mekano-Serverless** — login do cliente (RN-062), depois login da equipe e dos serviços (RN-063) e o limite de tentativas (RN-064, depois de RN-064-1 e 2: tabela e permissão). A rota é `POST /auth/token`. Habilita validar o JWT nos demais.
4. **Supplies** — reserva por evento (pendente com requisição), baixa e desfazer, estoque mínimo `<`, fila `supplies-os-events.fifo`; deploy no cluster (RN-050-17).
5. **Billing** — relay do outbox, consumo dos eventos da OS, job de expiração, pagamento Mercado Pago e webhook, WhatsApp com reenvio, **Evolution API com schema próprio no banco do Billing (RN-028-7)**, adendo, `entregaLiberada`, Cucumber (RN-054); deploy no cluster (RN-050-14).
6. **Execution** — Terraform e DynamoDB, fila de entrada, fila de execução com recriação na reaprovação, finalização por evento; deploy no cluster (RN-050-15). Maior volume de infraestrutura nova.
7. **Autorização (RN-046)** em todos os serviços, com o contrato de token estável (token de equipe e de serviço dependem da RN-063).
8. **Qualidade transversal (RN-052 a RN-055)**: medir a cobertura de cada serviço primeiro; depois JaCoCo com gate (Serverless inclusive), SonarCloud em todos (inclusive observabilidade), ruleset da `main` e `CODEOWNERS`. Na observabilidade: `terraform validate`, formatação, lint e Sonar (RN-052-7).
9. **Observabilidade (RN-056)** por último: alvos, painéis e alertas dos 5 serviços; Grafana com senha em segredo, senha trocada, acesso restrito (RN-056-16) e retenção de 7 dias (RN-056-12 e 13); depende do cluster da OS.

### 7. O que o `gm-dev` precisa saber

- **Repositórios:** `C:\Users\victo\Desktop\fiap-software-architecture\<repo>` (nomes e HEADs congelados em `PROJECT_CHARTER.md` §1.1: OS `b368afb` develop, Billing `0e34086`, Execution `45230a7`, Registry `2305a99`, Supplies `1b286b3`, Serverless `e1d22b8`, Observabilidade `7ca89b9`, shared-infra `f5e0fc4` develop). **Nenhum repositório foi alterado até aqui (20/12/2026).** Confirmar que o HEAD ainda é o congelado antes de editar.
- **Stack:** Java 17 + Quarkus, Maven multi-módulo hexagonal (`*-domain`, `*-application`, `*-infrastructure`, `*-rest`), PostgreSQL 16 com Flyway, DynamoDB no Execution, SNS/SQS FIFO com outbox e consumidor idempotente, Terraform, GitHub Actions e EKS. Sem front-end.
- **Features estão `draft`:** pedir ao operador a revisão (`draft` → `ready`) e a ativação da RN âncora antes de executar; `autonomy: review-each-task`.
- **Nunca editar** REQUIREMENTS, specs, analysis, DECISIONS, CHANGE_REQUESTS ou o charter; divergência entre spec e código vira PEND ou CR.
- **Nomes "propostos"** (§4 item 8) precisam de confirmação antes de virar contrato público.
- **DoD e estratégia de teste:** `quality/DEFINITION_OF_DONE.md` e `quality/TEST_STRATEGY.md` (gates: JaCoCo 80%, SonarCloud, Cucumber no Billing, PR + CI verde + 1 aprovação na `main`).
- **Sem tracker:** o charter não define tracker; não criar issues.
- **Segredos:** nunca versionar chaves, tokens ou senhas; usar GitHub Secrets e Secrets Manager.

- **Task superada:** na feature RN-050, as tasks 14 a 17 foram reescritas como deploy no cluster compartilhado; o texto antigo (rede e cluster por serviço) vale **só como histórico**, pela ADR-021. Criar rede e cluster **apenas** na RN-050-13 (OS).
- **Perfil do cliente:** sempre `cliente`, sem API de alteração (RN-062); `groups` do token do cliente é `["cliente"]`.
- **Tentativas de login:** não usar o Registry para o contador (credencial somente leitura); usar a tabela DynamoDB da função (RN-064), com relógio injetável nos testes (TEST_STRATEGY L-13).
- **Divergência spec × código** continua virando PEND ou CR, nunca edição de spec.

### 8. Verificações no fechamento

- `golmet validate`: 0 erro, 0 aviso (286 arquivos, RN 64, PEND 14, CR 8, ADR 21, Feature 64, Task 270, Spec 128).
- `quality/PROPAGATION_STATUS.md`: criado em 20/12/2026; as 8 CRs sem artefato stale.
- `quality/VALIDATION_REPORT.md`: ⚠️ aprovado com reservas (atualizado pela CR-008).
- `quality/TRACEABILITY.md`: cobre RN-001 a RN-064, CR-008 e ADR-021.

---
