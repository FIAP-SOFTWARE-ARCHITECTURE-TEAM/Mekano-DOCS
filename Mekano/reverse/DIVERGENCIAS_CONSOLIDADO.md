# DIVERGÊNCIAS CONSOLIDADO — Mekano (monólito × microsserviços e contratos serviço × serviço)

> Consolidação final (rodada Supplies, 2026-12-17) das seções 13 e 14 dos reports de `OS-Service` (13 linhas), `Billing` (11), `Execution` (11), `Registry` (11) e `Supplies` (12) = **58 linhas de origem**, agrupadas em 10 temas. Legado = Mekano-API @ 96d66e5; micros: OS @ b368afb, Billing @ 0e34086, Execution @ 45230a7, Registry @ 2305a99, Supplies @ 1b286b3. São fatos observados; qual comportamento vale é decisão do negócio (vira PEND/U do BC de origem, nunca RN). As evidências linha a linha ficam na seção 13 de cada relatório (coluna "Origem"); aqui só as âncoras dos contratos quebrados. Fase 3 (Lambda CPF, infra K8s, infra de banco) fora de escopo.

## A. Divergências monólito × microsserviços (por tema)
Legenda de tipo: **Δ-regra** = comportamento de negócio mudou; **Δ-arquitetura** = mudança estrutural esperada (monólito → serviços); **paridade** = preservado; **risco** = lacuna que pode quebrar o fluxo ponta a ponta.

### A.1 Ciclo da OS e estados
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-01 | Cancelar durante a execução | EM_EXECUCAO pode ir a CANCELADA | OS proíbe (422); Execution só reage a OSCancelada, sem comando próprio | Δ-regra | OS §13 #1; Execution §13 #9 |
| D-02 | CANCELADA → ENTREGUE | CANCELADA transita para ENTREGUE | CANCELADA é terminal; só `statusEntrega` vira ENTREGUE | Δ-regra | OS §13 #2 |
| D-03 | Estados operacionais | 8 StatusOS; sem pausa | Execution tem 10 estados próprios (PAUSADA, FINALIZACAO_SOLICITADA, FALHA_FINALIZACAO) que a OS não vê | Δ-arquitetura | Execution §13 #3, #4 |
| D-04 | Fila de produção e mecânico | sem fila; mecânico só ao iniciar a execução | fila explícita com prioridade 0–9 manual; mecânico opaco atribuível já na fila | Δ-regra | Execution §13 #1, #2 |
| D-05 | Finalização da execução | síncrona e transacional; falha de cobrança reverte a finalização | assíncrona (202 + outbox + timeout 10 min + reprocesso manual); falha de Billing não reverte a OS; **no HEAD a finalização iniciada no Execution não encerra a OS** | risco | OS §13 #10; Execution §13 #8 |

### A.2 Orçamento, SLA e aprovação
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-06 | Dono do orçamento | gerado dentro da OS ao fim do diagnóstico, com preço corrente | agregado do Billing criado por REST com itens livres; sem consumo de `DiagnosticoFinalizado`; OS guarda snapshot de preço por item | Δ-arquitetura | OS §13 #3, #9; Billing §13 #1 |
| D-07 | SLA de 72 h | job de 12 h expira o orçamento e cancela a OS | OS não tem SLA; Billing só bloqueia aprovar/reprovar vencido (422); EXPIRADO inalcançável, sem job nem evento | risco | OS §13 #3; Billing §13 #2 |
| D-08 | Aprovar/reprovar | públicos por UUID; reprovar exige motivo; a OS reage (reserva, WhatsApp) | sem autenticação; reprovar sem motivo; só muda o orçamento, sem efeito na OS | risco | Billing §13 #3 |

### A.3 Pagamento e cobrança
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-09 | Pagamento mock × real | confirmação simulada (2 s, MOCK-xxxx) | manual (referência do operador) e QR dinâmico Mercado Pago real (fake em dev) | Δ-regra | Billing §13 #4 |
| D-10 | Estado de pagamento | `StatusPagamento` embutido na OS | `statusEntrega` na OS; `Pagamento` (3 estados) e `PedidoPagamento` (7) no Billing | Δ-arquitetura | OS §13 #4; Billing §13 #9 |
| D-11 | Geração da cobrança | listener síncrono de OSFinalizada (AGUARDANDO_PAGAMENTO automático) | só por chamada REST ao Billing; Billing não consome OSFinalizada | risco | Billing §13 #5, #11 |
| D-12 | Pré-requisito e confirmação | pagamento depende da OS finalizada; confirmar atualiza a OS | exige orçamento APROVADO (e OS vinculada no QR), sem checar a OS; confirmação grava evento no outbox **sem relay** e com contrato divergente | risco | Billing §13 #6, #7 |

### A.4 Estoque (reserva, baixa, mínimo)
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-13 | Reserva sem saldo | reserva sem validar e abre requisição de compra (ORDEM_SERVICO) pelo faltante | OS espera 409; **Supplies aceita a reserva sem 409 e sem requisição** (disponível fica negativo) | risco | OS §13 #6; Supplies §13 #1 (PEND-SUP-001) |
| D-14 | Baixa de estoque | baixa o reservado ao INICIAR a execução | OS consome ao FINALIZAR; Execution não toca estoque e, por D-05, a baixa não ocorre; doc do Supplies ainda diz "ao iniciar" | risco | OS §13 #5; Execution §13 #5, #6; Supplies §13 #5 (PEND-SUP-010) |
| D-15 | Liberado para execução | OS calcula `liberadoParaExecucao` (orçamento aprovado e disponível ≥ quantidade) | Execution não checa estoque; segue o status da OS | Δ-regra | Execution §13 #7 |
| D-16 | Dono do estoque | dentro da peça (catálogo + saldos) | Registry só catálogo; Supplies tem `estoque` por `peca_uuid` com ledger idempotente (novo) | Δ-arquitetura | Registry §13 #4; Supplies §13 #9, #10 |
| D-17 | Critério e definição do mínimo | disponível < mínimo; mínimo > 0; peça ativa; mínimo editado no cadastro | disponível <= mínimo; mínimo 0 entra; mínimo só pelo seed | Δ-regra | Supplies §13 #3, #4, #12 (PEND-SUP-003) |

### A.5 Compras e NF de entrada
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-18 | Requisição automática por mínimo | evento de mínimo atingido cria requisição ESTOQUE_MINIMO | nenhum gatilho; só POST manual | risco | Supplies §13 #2 (PEND-SUP-002) |
| D-19 | COMPRA_APROVADA | estado sem endpoint nem criador | idem (aceito no receber, sem criador) | paridade | Supplies §13 #6 (PEND-SUP-008) |
| D-20 | Registro de NF | exige PRODUTO_RECEBIDO, chave de 44 dígitos única, credita itens | idem, em transação local e com idempotência por NF; **sem unicidade por requisição** (duas NFs creditam duas vezes) | paridade + risco | Supplies §13 #7 (PEND-SUP-004) |
| D-21 | Cancelamento de NF | não observado | novo: estorna o estoque; 409 e rollback se faltar saldo | Δ-regra | Supplies §13 #8 (PEND-SUP-006) |

### A.6 Cadastros (clientes, veículos, serviços, peças)
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-22 | Validação cliente/veículo na OS | existência (404) e atividade (422); sem checar vínculo | inativo = 404; veículo deve pertencer ao cliente | Δ-regra | OS §13 #7 |
| D-23 | Exclusão com OS ativa | cliente/peça: 409 com OS ativa | Registry exclui logicamente sem verificar OS | risco | Registry §13 #3 |
| D-24 | Regras de cadastro | valor de peça ≥ 0; endereço com número e bairro; CPF único global; veículo só checa cliente existente | valor > 0 (CHECK); endereço opcional; CPF único entre ativos (índice parcial); veículo exige cliente ativo | Δ-regra | Registry §13 #5, #6, #7, #8 |
| D-25 | API e identificação | `/api/v1`, `PUT /{id}/ativar`; só CPF (charter cita CPF/CNPJ) | `/api/v4`, `PATCH /{uuid}/reativar`; só CPF | Δ-arquitetura / paridade | Registry §13 #1, #2, #10, #11 |

### A.7 Perfis e autenticação
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-26 | Autorização | `@RolesAllowed` ativo (perfis admin, atendente, mecânico, financeiro, cliente) | **nenhum endpoint protegido** em OS (roles comentadas), Billing, Execution, Registry e Supplies; sem emissor de token de serviço | risco | OS §13 #8; Billing §13 #8; Execution §13 #10; Registry §13 #9; Supplies §13 #11 |

### A.8 Notificação e auditoria
| ID | Tema | Legado | Microsserviço | Tipo | Origem |
|---|---|---|---|---|---|
| D-27 | WhatsApp ao cliente | observers enviam WhatsApp e recebem sim/não | nenhum serviço envia; Evolution fora de escopo; Javadocs ainda citam WhatsApp como consumidor | risco | OS §13 #11; Billing §13 #10 |
| D-28 | Auditoria | tabela/consulta de auditoria da OS | OS publica `OsTransitioned` sem tabela; Execution tem histórico próprio (operador sempre "system") | Δ-arquitetura | OS §13 #13; Execution §13 #11 |
| D-29 | Endpoints previstos | `detalhamento`, `confirmar-pagamento` no plano | ausentes no Resource da OS | Δ-arquitetura | OS §13 #12 |

Cobertura: as 58 linhas de origem estão mapeadas em D-01…D-29 (OS 13/13, Billing 11/11, Execution 11/11, Registry 11/11, Supplies 12/12).

## B. Contratos serviço × serviço (estado no HEAD)
| ID | De → Para | Contrato | Estado | Evidência / destino |
|---|---|---|---|---|
| C-01 | OS → Registry (4 GETs `/api/v4/{clientes,veiculos,servicos,pecas}/{uuid}`) | `{uuid, isActive, …}`; 404 = inexistente; Authorization repassado | **compatível** (Registry ignora a autenticação; cache da OS 60/120 s) | Registry §14.1; Registry PEND-REG-001, PEND-REG-015 |
| C-02 | OS → Supplies (`POST /api/v4/internal/estoque/movimentos`) | `{pecaUuid, tipo, quantidade, origem "EXTERNO", referenciaUuid, idempotencyKey}`; 200/201; 409 = insuficiente | **compatível no formato; quebrado no sentido da reserva** (Supplies não devolve 409 na RESERVA; 409 só em CONSUMO/LIBERACAO/DEBITO) | Supplies §14.2; Supplies PEND-SUP-001; OS PEND-OS-010 |
| C-03 | Supplies → Registry (`POST /api/v4/internal/pecas/batch`) | `{pecaUuids}` → `{pecas[], naoEncontradas[]}` | **compatível**; limite de 100 UUIDs sem tratamento no Supplies (vira 503) | Supplies §14.1; Supplies PEND-SUP-011 |
| C-04 | Billing → OS (`os-inbound.fifo`: OrcamentoAprovado/Reprovado/Expirado, PagamentoConfirmado) | JSON `{eventId, eventType, osUuid, orcamentoUuid?}` | **quebrado**: o Billing não emite no HEAD (sem relay/job; o `PagamentoConfirmado` do outbox tem contrato diferente e não é publicado); a OS espera os 4 tipos | [Mekano-Billing-Service-API billing-infrastructure/src/main/java/com/fiap/mekano/billing/infrastructure/mapper/OutboxEventEntityMapper.java:25 @0e34086] `entity.eventType = PagamentoConfirmadoEvent.class.getSimpleName();` · [Mekano-OS-Service-API os-infrastructure/src/main/java/com/fiap/mekano/os/infrastructure/event/OsInboundSqsConsumer.java:88 @b368afb] `case "OrcamentoAprovado" -> osService.registrarAprovacaoOrcamento(payload.osUuid(), payload.orcamentoUuid());` · Billing PEND-BIL-001/PEND-BIL-006 |
| C-05 | OS → Billing (`os-events.fifo` → `billing-os-events.fifo`) | `DiagnosticoFinalizado` (orçamento) e `OSFinalizada`/`OSCancelada` (cobrança) | **quebrado/ausente**: fila assinada com filtro só de `DiagnosticoFinalizado` e sem consumidor; OSFinalizada/OSCancelada nem chegam | [Mekano-Billing-Service-API terraform/app/messaging.tf:14 @0e34086] `resource "aws_sqs_queue" "billing_os_events" {` · Billing PEND-BIL-004; OS PEND-OS-009 |
| C-06 | Execution → OS (REST `/api/v1/os/{id}/…`) | iniciar-diagnostico, finalizar-diagnostico, iniciar-execucao, `/status` | **compatível**; sem autenticação nos dois lados (se as roles da OS voltarem, as chamadas viram 503) | Execution §14.1; Execution U-EXE-004 |
| C-07 | OS → Execution (`os-events.fifo` → `execution-os-events.fifo`, 5 tipos) | eventos da OS com atributo `eventType` | **compatível no contrato**; a fila e a assinatura do Execution existem só no LocalStack (sem Terraform) | Execution §14.1; Execution U-EXE-007 |
| C-08 | Execution → OS (`ExecucaoFinalizada` em `os-inbound.fifo`) | evento v1.0 para finalizar a OS e consumir peças | **quebrado**: a OS descarta o tipo e o Execution não chama `finalizar-execucao`; a OS nunca encerra pelo Execution (sem baixa de peças nem cobrança) | [Mekano-Execution-Service-API execution-application/src/main/java/com/fiap/mekano/execution/application/event/ExecucaoFinalizadaPayload.java:31 @45230a7] `EVENT_TYPE = "ExecucaoFinalizada"` · OS PEND-OS-002; Execution PEND-EXE-001 |
| C-09 | Permissão de envio a `os-inbound.fifo` | Billing declara `sqs:SendMessage`; Execution e OS não | **pendente** (Execution sem Terraform) | OS U-OS-015; Execution U-EXE-002 |
| C-10 | Registry ↔ Supplies (seed) | UUIDs fixos `5555…` e `6666…` nos dois seeds | **compatível** (dependência implícita de seed) | Supplies CAND-SUP-023; Registry CAND-REG-035 |
| C-11 | Billing/Execution ↔ Supplies/Registry, Billing ↔ Execution, Supplies → OS/Billing/Execution | — | **sem contrato** (confirmado em cada BC) | Billing §14.1; Execution §14.1; Supplies §14.1 |
| C-12 | Autenticação serviço-a-serviço | token de serviço (`service:estoque`, `service:execution`) | **inexistente em todos os micros**; hoje "compatível por ausência" | Supplies PEND-SUP-009; Execution U-EXE-008; OS U-OS-001, U-OS-005 |
| C-13 | Billing → Mercado Pago (externo) | Orders API com POS pré-cadastrado e webhook | em uso (prod); cadastro de loja/POS e URL do webhook pendentes | Billing U-BIL-004 |

Resumo dos contratos: 13 identificados — **compatíveis 5** (C-01, C-03, C-06, C-07, C-10), **compatíveis no formato mas quebrados no sentido 1** (C-02), **quebrados/ausentes 3** (C-04, C-05, C-08), **pendentes 2** (C-09, C-13), **sem contrato 1** (C-11), **por ausência 1** (C-12).

## C. Leitura ponta a ponta (fluxo feliz no HEAD)
1. Cadastro → OS: OS lê cliente/veículo/peça do Registry (C-01) — funciona.
2. Diagnóstico → orçamento: a OS publica `DiagnosticoFinalizado`, mas o Billing não consome (C-05) — **o orçamento não nasce automaticamente**.
3. Aprovação: ninguém emite `OrcamentoAprovado` no Billing (C-04) — a OS não avança de AGUARDANDO_APROVACAO sem emissão externa.
4. Reserva de peças: a OS reserva no Supplies (C-02), que aceita sem saldo e sem repor (D-13, D-18).
5. Execução: o Execution coordena fila/pausa (C-06, C-07), mas sua finalização não chega à OS (C-08) — **sem baixa de peças (D-14) e sem cobrança (D-11)**.
6. Pagamento → entrega: o `PagamentoConfirmado` do Billing não chega à OS (C-04, D-12).
Esses seis pontos concentram os PEND "(blocking)" dos BCs OS, Billing, Execution e Supplies.

## D. Infraestrutura e login serverless × documentos do produto (rodada 2026-12-19)

> Origem: seção 13 dos relatórios de `Serverless` (7 linhas), `Infra-K8s` (6), `Infra-Database` (5), `Observability` (5) e `SharedInfra` (8) = **31 linhas**, agrupadas em 8 temas. Hashes: Mekano-Serverless @ e1d22b8; Mekano-Infrastructure-K8s @ 6850983; Mekano-Infrastructure-Database @ 0a0abb2; Mekano-infrastructure-Observability @ 7ca89b9; mekano-shared-infra @ f5e0fc4 (develop). São fatos observados contra `REQUIREMENTS.md`, `DECISIONS.md` e `specs/` (que não foram editados); qual lado vale é decisão do operador (vira PEND/U do BC de origem, nunca RN). Evidência linha a linha nas filas `reverse/<BC>/CANDIDATES.md`.

| ID | Tema | Documento do produto | O que os repositórios mostram | Tipo | Origem |
|---|---|---|---|---|---|
| D-60 | Dados que a função de login lê | ADR-012/ADR-016 e `specs/SECURITY.md` §1: só `UUID`, `CPF` e `IS_ACTIVE` | Lê também `display_name`, `status` e `roles`; grava `name` no JWT | Δ-regra (dado pessoal a mais) | Serverless S-01; PEND-SLS-001 |
| D-61 | Banco lido pela função de login | ADR-012: banco do Registry, credencial somente leitura | Procura o RDS `mekano-<env>` do monólito; a view `auth_customer_view` só existe no legado (V40); credencial de GitHub Secrets sem prova de somente leitura | risco | Serverless S-02, S-06; Infra-Database D-04; PEND-SLS-002, PEND-SLS-005, PEND-DB-002 |
| D-62 | Escopo da função de login | ADR-001: função fora do escopo | Código, CI e IaC existem; cópia idêntica em `mekano-shared-infra/lambdas/auth`; é preciso novo ADR que substitua a ADR-001 | contexto mudou | Serverless S-03; PEND-SLS-006 |
| D-63 | Claims do JWT do cliente | `specs/ARCHITECTURE.md` §9.2 item 2 (em aberto): perfil `CLIENTE`, `clienteUuid`, `iss` esperado `mekano-api` | `iss`=`aud`=`mekano-api`, `sub`=UUID, `name`, `groups=["cliente"]`, `jti`, TTL 900 s, Ed25519 (`kid` `mekano-ed25519-01`) | resposta à questão aberta | Serverless S-04; PEND-SLS-003 |
| D-64 | Emissor e validação de tokens | RN-046: emissor externo emite equipe, cliente e serviço; serviços validam | A função só emite token de cliente; o monólito (Mekano-API) também assina; chave pública compartilhada em Secrets Manager (`shared-infra`) e Secret K8s (monólito); o authorizer do gateway previsto não existe; o gateway do repo K8s não tem authorizer | lacuna / risco | Serverless S-05; Infra-K8s K-04, K-05; SharedInfra H-03, H-04; PEND-SLS-004, PEND-K8S-003, PEND-SHI-005, PEND-SHI-006 |
| D-65 | Papel de cada repositório de infra frente à RN-050 | RN-050: infra, manifestos e deploy por serviço | `Infra-K8s` e `Infra-Database` (arquivados) servem só ao monólito; `mekano-shared-infra` é o modelo-alvo (base + `terraform/{database,app}` por serviço), com 4 de 8 stacks ativas, e duplica VPC/cluster do repo K8s; Execution sem infra em qualquer repositório | parcial / Δ-arquitetura | Infra-K8s K-01; Infra-Database D-03; SharedInfra H-01; PEND-K8S-001, PEND-DB-001, PEND-SHI-001, PEND-SHI-002; U-SHI-005 |
| D-66 | DynamoDB do Execution | RN-051 e ADR-009: fila e histórico do Execution em DynamoDB | Nenhum DynamoDB de dados nos 5 repositórios (só tabelas de lock de state); nenhuma tabela, IRSA, fila ou rota do Execution | lacuna | Infra-K8s K-02; Infra-Database D-02; SharedInfra H-02; CAND-SHI-015; PEND-SHI-003 |
| D-67 | Observabilidade (RN-056/ADR-011/RN-048) | Prometheus e Grafana em todo microsserviço; métricas, logs JSON e correlation id; alerta de falha | A stack existe (ADR-011 verificado; sem Datadog/New Relic), mas raspa só o monólito; 4 dashboards e 5 alertas por e-mail são do legado (`os_*`); alertas com `noDataState: OK`; sem correlation id; agente de métricas do cluster não implantado | lacuna | Observability O-01…O-03; PEND-OBS-001…PEND-OBS-005 |

Contratos entre os repositórios novos (estado no HEAD): rota do login `POST /auth/token` (README e gateway K8s) × `POST /api/auth/token` (gateway shared-infra) — PEND-SLS-007; namespace `mekano-system` × `mekano` — PEND-K8S-002; Kubernetes 1.34 (K8s) × 1.32 (shared-infra); README do K8s e do Database ainda citam VPC `10.30.0.0/16` e peering, o código não — U-K8S-003, U-DB-001.
