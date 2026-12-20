# Glossário DEV — Mekano

> Termos técnicos do produto. Derivado de REQUIREMENTS.md, DECISIONS.md, `specs/DATA_MODEL.md` e `specs/API_CONTRACTS.md`.

## Saga

**Definição:** sequência de transações locais de vários serviços, ligadas por eventos, em que cada etapa tem uma compensação. No Mekano é **coreografada**, sem orquestrador central (RN-049, ADR-010).
**DDD Classification:** Process (padrão de processo distribuído)
**Relations:** Outbox, Compensation, Domain Event
**Do not confuse with:** transação distribuída com commit em duas fases; nada disso é usado.

## Compensation

**Definição:** ação disparada por evento que desfaz o efeito de uma etapa anterior, sem chamada direta entre serviços. Exemplo: `CobrancaFalhou` faz a OS voltar ao status anterior, o Supplies desfazer a baixa de peças e o Execution reabrir a execução em Em reparo (RN-014, CR-001, CR-002).
**DDD Classification:** Domain Event (reação)
**Relations:** Saga, CobrancaFalhou, OsTransitioned
**Do not confuse with:** rollback de banco, que é local e síncrono.

## Outbox

**Definição:** tabela (ou, no Execution, item DynamoDB) gravada na mesma transação da mudança de negócio, lida por um relay que publica no SNS ou SQS. Garante que o evento só existe se o negócio foi confirmado.
**DDD Classification:** Infraestrutura de mensageria
**Relations:** Idempotent Consumer, Relay, DLQ
**Do not confuse with:** o `processed_events`, que é a tabela de entrada.

## Idempotent Consumer

**Definição:** consumidor que grava `processed_events` (`eventId` único) na mesma transação da mudança de negócio, para tolerar entrega *at-least-once* e reenvios (RN-008).
**DDD Classification:** Padrão de integração
**Relations:** Outbox, eventId
**Do not confuse with:** deduplicação do SQS FIFO, que cobre só a janela de 5 minutos.

## DLQ (Dead-Letter Queue)

**Definição:** fila de erros. Mensagem inválida ou incompleta vai direto a ela, com registro e sem reentregas; a falha definitiva gera alerta e métrica (RN-047, RN-048).
**DDD Classification:** Infraestrutura de mensageria
**Relations:** SQS FIFO, Outbox
**Do not confuse with:** reentrega por *visibility timeout*.

## OsTransitioned

**Definição:** evento da OS publicado em toda mudança de status, com `statusAnterior`, `statusNovo`, usuário e perfil. O Execution o usa para reconciliar seu estado, inclusive após uma compensação.
**DDD Classification:** Domain Event
**Relations:** os_status_historico, ExecucaoFinalizada
**Do not confuse with:** `OSFinalizada`, `OSCancelada`, que são eventos de negócio específicos.

## ExecucaoFinalizada

**Definição:** evento v1.0 do Execution, enviado a `os-inbound.fifo`, que faz a OS finalizar (RN-007). Reenvio usa o mesmo `eventId` (RN-008).
**DDD Classification:** Domain Event
**Relations:** Outbox, Idempotent Consumer
**Do not confuse with:** `OSFinalizada`, publicado pela OS depois de finalizar.

## CobrancaFalhou

**Definição:** nome **proposto** (ainda não confirmado pelo operador) para o evento do Billing que avisa a falha da cobrança automática (CR-001). A OS volta ao status anterior por compensação, o Supplies desfaz a baixa de peças e o Execution reabre a execução em Em reparo (RN-014, CR-002).
**DDD Classification:** Domain Event
**Relations:** Compensation, OSFinalizada
**Do not confuse with:** `PagamentoEstornado`, que reverte um pagamento já feito.

## Orçamento / Adendo (Budget / Addendum)

**Definição:** `Orcamento` é o agregado do Billing (`PENDENTE`, `APROVADO`, `REPROVADO`, `EXPIRADO`, `CANCELADO`); o adendo é um `Orcamento` com `TIPO = ADENDO` e `ORCAMENTO_ORIGEM_UUID`, emitido pelo Billing a pedido do mecânico, com só os itens novos e prazo de 72 h da emissão; se volta a `PENDENTE` por recusa de reserva, `EXPIRA_EM` é recalculado e o prazo recomeça (RN-020, RN-043, RN-059, CR-005). O orçamento `CANCELADO` e substituído não gera evento para a OS (RN-018, CR-005).
**DDD Classification:** Aggregate Root
**Relations:** itens_orcamento, Pagamento, PedidoPagamento
**Do not confuse with:** item de OS (`os_itens`), que é snapshot na OS e guarda o orçamento ou adendo de origem em `ORCAMENTO_ORIGEM_UUID` (nome proposto, CR-005).

## PedidoPagamento

**Definição:** pedido de pagamento do Mercado Pago (QR dinâmico) com 7 estados; um orçamento pode ter vários, e há um único `Pagamento` por orçamento.
**DDD Classification:** Aggregate Root
**Relations:** Pagamento, Webhook
**Do not confuse with:** `Pagamento`, confirmação manual de 3 estados.

## Webhook (Mercado Pago)

**Definição:** aviso HTTP do Mercado Pago ao Billing, validado por HMAC-SHA256 do `x-signature`; sem assinatura válida é recusado (RN-027).
**DDD Classification:** Anti-corruption layer
**Relations:** PedidoPagamento, PagamentoConfirmado
**Do not confuse with:** sincronização manual do pedido.

## Service Token

**Definição:** JWT com papel `service:<nome>` usado nas chamadas entre serviços (RN-046). Emitido pela **mesma função de login do Mekano-Serverless** que emite os tokens de cliente e de equipe (RN-063, ADR-017); os serviços apenas o validam, com a chave pública JWT compartilhada. Cada serviço o recebe da função apresentando um **identificador e um segredo guardados no Secrets Manager** (CR-007, PEND-009; rota e campos **propostos**, `API_CONTRACTS.md` §10.2).
**DDD Classification:** Segurança
**Relations:** Perfis, JWT, Função de login
**Do not confuse with:** token do cliente, emitido pela função de login só para pessoa física, por CPF (ADR-016; a ADR-015 foi substituída). A função lê UUID, CPF, nome, status e perfil (sempre `cliente`) do cadastro de clientes (ADR-018, RN-062, CR-008).

## Reserva pendente (pending reservation)

**Definição:** reserva de peça aceita sem saldo suficiente. Fica registrada **no ledger do Supplies** (disponível negativo) e ligada a uma requisição de compra `ORDEM_SERVICO`; chega ao Supplies por evento da OS (RN-011, CR-002). Não é a reserva recusada (RN-043, `ReservaPecasRecusada`).
**DDD Classification:** Entity (movimento do ledger)
**Relations:** Ledger, Disponível, ReservaPecasSolicitada
**Do not confuse with:** reserva efetiva, com saldo disponível.

## ReservaPecasSolicitada

**Definição:** nome **proposto** do evento da OS, publicado ao consumir `OrcamentoAprovado`, que pede ao Supplies a reserva das peças da OS ou do adendo (RN-011, RN-036). Substitui a chamada REST da OS ao Supplies.
**DDD Classification:** Domain Event
**Relations:** Reserva pendente, Outbox
**Do not confuse with:** `OSFinalizada`, que dispara a baixa definitiva.

## Ledger (movimentos_estoque)

**Definição:** livro-razão idempotente do Supplies: todo movimento (`CREDITO`, `DEBITO`, `RESERVA`, `LIBERACAO`, `CONSUMO`) com saldos antes e depois e chave única (`IDEMPOTENCY_KEY`).
**DDD Classification:** Entity (append-only)
**Relations:** Estoque, Reserva
**Do not confuse with:** o saldo em `estoque`, que é o estado atual.

## Disponível (disponivel)

**Definição:** `SALDO_ATUAL - SALDO_RESERVADO`; pode ficar negativo com reserva pendente (RN-011). Critério de mínimo: disponível **abaixo** do mínimo (RN-038, ADR-014).
**DDD Classification:** Value Object (calculado)
**Relations:** Estoque, Solicitação de compra
**Do not confuse with:** `SALDO_ATUAL`.

## Fila de execução (queue)

**Definição:** leitura do índice esparso `gsi_fila` do DynamoDB (`FILA_STATUS`, `FILA_ORDEM`) que ordena por status (Em execução, Aguardando execução, Aguardando aprovação, Em diagnóstico, Recebida), depois pela prioridade manual de 0 a 9 (**9 é a mais alta**) e, em seguida, pela idade, em que `ENTROU_EM` da OS recriada na fila é o instante da recriação e a prioridade manual é mantida. Execuções em `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO`, finalizadas e entregues ficam **fora da fila** (RN-013, CR-002, CR-005, CR-007).
**DDD Classification:** Read Model
**Relations:** execucoes, ADR-009
**Do not confuse with:** SQS, que é mensageria.

## Sparse Index

**Definição:** índice DynamoDB em que só os itens com o atributo da chave aparecem; usado para excluir finalizadas e entregues da fila.
**DDD Classification:** Infraestrutura de dados
**Relations:** Fila de execução
**Do not confuse with:** índice parcial do PostgreSQL (`WHERE`), que cumpre papel parecido.

## Partial Unique Index

**Definição:** índice único com `WHERE` do PostgreSQL, usado para unicidade só entre ativos (CPF, placa, código) para "um orçamento vigente por OS" (RN-018, RN-058) e, proposto, para "uma requisição de estoque mínimo pendente por peça" (`ux_requisicoes_minimo_pendente`, RN-038, CR-005).
**DDD Classification:** Infraestrutura de dados
**Relations:** Soft Delete
**Do not confuse with:** `UNIQUE` global.

## Soft Delete

**Definição:** exclusão lógica (`IS_ACTIVE = false`, `DELETED_AT`) no Registry; consulta por identificador devolve o registro com o indicador de inativo (RN-033).
**DDD Classification:** Padrão de persistência
**Relations:** Partial Unique Index, RN-031
**Do not confuse with:** `DELETE` físico.

## Referência lógica (logical reference)

**Definição:** UUID de outro serviço guardado sem FK, porque cada serviço tem banco próprio (RN-051).
**DDD Classification:** Value Object
**Relations:** Registry, Supplies
**Do not confuse with:** FK entre tabelas do mesmo banco.

## Strangler (substituição do legado)

**Definição:** estratégia em que os microsserviços substituem o monólito `Mekano-API`, sem migração de dados (ADR-005).
**DDD Classification:** Estratégia de migração
**Relations:** Mekano-API
**Do not confuse with:** reescrita completa de uma vez.

## Evolution API

**Definição:** API de WhatsApp pela qual o Billing envia os avisos ao cliente e à recepção (RN-028, RN-024, CR-003). Credencial (URL, chave, instância) em segredo; o telefone do cliente vem do Registry por REST e o número da recepção é configuração do Billing (RN-061). Número enviado com DDI `55` acrescentado ao telefone de 10 ou 11 dígitos (RN-061, CR-004). **É implantada pelo repositório do Billing** (instância `mekano`, chave em segredo, manifestos copiados de `k8s/evolution*.yaml` do repositório K8s arquivado, volume persistente da sessão do WhatsApp; RN-028, CR-007) e usa um **schema próprio no banco do Billing** (nome proposto `evolution_api`; RN-028, CR-008; `DATA_MODEL.md` §2.2.8).
**DDD Classification:** Anti-corruption layer (integração externa)
**Relations:** Aviso (notification), Billing, Registry
**Do not confuse with:** provedor de e-mail, que não existe no produto.

## Aviso (notification)

**Definição:** mensagem de WhatsApp disparada por um evento do Billing (`OrcamentoGerado`, `OrcamentoAprovado`, `OrcamentoExpirado`, `PagamentoConfirmado` para o cliente; pagamento recusado ou expirado para a recepção). Não há endpoint; a falha de envio **não desfaz** o fato de negócio: o Billing registra o aviso (`avisos_whatsapp`, nome proposto), reenvia até 3 vezes, após 1, 5 e 15 minutos, e, persistindo a falha, gera alerta (RN-028, RN-048, CR-004, CR-005; `API_CONTRACTS.md` §6.6).
**DDD Classification:** Domain Event (reação)
**Relations:** Evolution API, Telefone do cliente
**Do not confuse with:** evento de domínio publicado em fila, que é outra coisa.

## ReservaPecasRecusada

**Definição:** nome **proposto** do evento publicado pelo Supplies, via outbox, em `os-inbound.fifo`, quando recusa a reserva pedida pela OS porque a peça não existe ou está inativa no Registry (RN-043, CR-003). A OS em `AGUARDANDO_EXECUCAO` volta a `AGUARDANDO_APROVACAO`, com perfil `SISTEMA` no histórico, o Billing refaz o orçamento e o Execution tira a OS da fila e a recria na reaprovação (CR-004). Se vier de adendo com a OS `EM_EXECUCAO`, a OS não muda e só o adendo volta a pendente.
**DDD Classification:** Domain Event (compensação)
**Relations:** ReservaPecasSolicitada, RefazerOrcamentoSolicitado, Compensation, Outbox
**Do not confuse with:** reserva pendente, que é reserva aceita sem saldo (RN-011).

## RefazerOrcamentoSolicitado

**Definição:** nome **proposto** do evento que a OS publica em `os-events.fifo` depois de consumir `ReservaPecasRecusada` (RN-043, CR-004). O Billing o consome: no orçamento inicial, cancela o orçamento aprovado (`CANCELADO`) e gera um novo com os mesmos itens e prazo de 72 horas recomeçando; no adendo, devolve o adendo a `PENDENTE` com o prazo de 72 horas recomeçando (`EXPIRA_EM` recalculado, CR-005). Para a OS, o adendo recusado faz retirar os itens pela referência `os_itens.ORCAMENTO_ORIGEM_UUID`.
**DDD Classification:** Domain Event (compensação)
**Relations:** ReservaPecasRecusada, OrcamentoGerado, Compensation
**Do not confuse with:** `OrcamentoReprovado` e `OrcamentoExpirado`, que cancelam a OS; aqui a OS não é cancelada.

## Token JWT (cliente)

**Definição:** token assinado em Ed25519 (EdDSA) emitido pela função de login depois do login por CPF (RN-062, ADR-017). Claims: `iss` e `aud` = `mekano-api`; `sub` = UUID do cliente; `name` = nome do cliente; `groups` = `["cliente"]`, **perfil único e não editável** (RN-062, CR-008; ajusta a ADR-020); `jti`; validade de 900 s. **Não há** claim `clienteUuid` nem perfil `CLIENTE`: o perfil é o valor `cliente` em `groups`. Os 5 serviços só o validam, com a chave pública JWT compartilhada.
**DDD Classification:** Segurança
**Relations:** Função de login, Service Token, Perfis
**Do not confuse with:** token de serviço (`service:<nome>`) e token de equipe, emitidos pela mesma função (RN-063).

## Função de login

**Definição:** função serverless do repositório **Mekano-Serverless** (canônico; a cópia em `mekano-shared-infra/lambdas/auth` é espelho) que recebe o CPF do cliente, lê o cadastro de clientes do banco do Registry com credencial somente leitura (UUID, CPF, nome, status e perfil `cliente`; ADR-012, ADR-018) e emite o token (RN-062). A mesma função emite os tokens de equipe e de serviço (RN-063): a equipe entra com **usuário e senha cadastrados no Registry** (lidos de `usuarios_equipe` com a **mesma credencial somente leitura**, exceção da ADR-012 estendida na CR-008) e cada serviço com **identificador e segredo no Secrets Manager**. A rota pública do login do cliente é **`POST /auth/token`** (ADR-020); as rotas de equipe e de serviço são **propostas**. **Limite de tentativas (RN-064):** 5 erradas por CPF ou usuário, ou por origem, bloqueiam por 15 minutos; contador proposto em DynamoDB próprio da função. A coluna de perfil do cliente no Registry (proposta `PERFIS`) tem CHECK de valor único `cliente`.
**DDD Classification:** Segurança (função serverless)
**Relations:** Token JWT, Service Token, Registry
**Do not confuse with:** serviço Quarkus; é uma função atrás de um gateway, sem API REST própria dos 5 serviços.

## Observabilidade

**Definição:** métricas (Prometheus, `/q/metrics`), logs JSON com `X-Correlation-Id` (Loki, coletados pelo Alloy) e painéis e alertas (Grafana) dos **5 serviços**, na pilha do repositório `Mekano-infrastructure-Observability` (RN-056, CR-006), com Grafana de senha em segredo e acesso restrito e **retenção de 7 dias** no Prometheus e no Loki (CR-008). O repositório não tem gate de cobertura de 80%: valida Terraform, formatação, lint e Sonar (RN-052, CR-008). Estado atual (raspa só o monólito) é divergência; ver `specs/ARCHITECTURE.md` §6.1.
**DDD Classification:** Infraestrutura
**Relations:** Alerta, Correlation id
**Do not confuse with:** alerta de falha de processamento da fila (RN-048), que é um dos alertas da pilha.

## Usuários da equipe (usuarios_equipe)

**Definição:** cadastro **proposto** no banco do Registry dos integrantes da equipe (mecânico, recepção, almoxarife e administrador) que entram com usuário e senha na função de login (RN-063, CR-007). A senha é guardada só como hash; a função de login lê só as colunas de login, com a mesma credencial somente leitura do cliente (CR-008). O **administrador cadastra** os usuários (`POST /usuarios-equipe`, proposto) e o **primeiro administrador nasce do seed** (ADR-003). A tabela e as colunas são propostas (`DATA_MODEL.md` §2.3.5); troca de senha, edição e inativação não estão definidas.
**DDD Classification:** Segurança (cadastro)
**Relations:** Função de login, Token JWT, Registry
**Do not confuse with:** cadastro de clientes (`clientes`), identificado por CPF.
## Limite de tentativas de login (RN-064)

**Definição:** controle da função de login que bloqueia por **15 minutos** novas tentativas depois de **5 tentativas erradas** para o mesmo CPF ou usuário, ou a partir da mesma origem (CR-008). Contadores independentes (qualquer um bloqueia), contagem inclusive para CPF ou usuário inexistentes, resposta `429` com `Retry-After` (ERR-079) e contador em DynamoDB `login_tentativas` com TTL e hash (HMAC) do CPF e do usuário: **todos propostos** (`API_CONTRACTS.md` §10.4, `DATA_MODEL.md` §2.6).
**DDD Classification:** Segurança
**Relations:** Função de login, Token JWT, Usuários da equipe
**Do not confuse with:** limite de taxa genérico do gateway, que não distingue CPF ou usuário nem dá o bloqueio de 15 minutos.

## Cluster compartilhado (ADR-021)

**Definição:** a rede e o cluster Kubernetes (EKS) são **criados pelo repositório da OS** (Mekano-OS-Service-API) e compartilhados; Billing, Execution, Registry e Supplies fazem o deploy nele, com namespace, banco e pipeline próprios (RN-050, ADR-021, CR-008). Cria dependência de ordem: a OS é implantada primeiro.
**DDD Classification:** Infraestrutura
**Relations:** Observabilidade, Função de login
**Do not confuse with:** `mekano-shared-infra`, repositório que agora é só referência e histórico (ADR-019).
