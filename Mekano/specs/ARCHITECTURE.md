# Architecture — Mekano

> **Derived from:** REQUIREMENTS.md (RN-001 a RN-064), CR-001, CR-002, CR-003, CR-004, CR-005, CR-006, CR-007, CR-008, DECISIONS.md (ADR-001 a ADR-021; a ADR-001 foi substituída pela ADR-017 e a ADR-015 pela ADR-016; a ADR-018 amplia a ADR-012 e é ajustada pela ADR-020; a ADR-019 define a infraestrutura por serviço e é ajustada pela ADR-021, que compartilha rede e cluster), `meetings/2026-12-19-11.md`, `meetings/2026-12-19-12.md`, DATA_MODEL.md, API_CONTRACTS.md, PROJECT_CHARTER.md, `reverse/<BC>/REVERSE_REPORT_*`, `reverse/DIVERGENCIAS_CONSOLIDADO.md` e `reverse/FASE4_LACUNAS.md`.
> **Last updated:** 20/12/2026 (CR-008)

O Mekano é **um produto único** de 5 microsserviços independentes (OS, Billing, Execution, Registry, Supplies), que substituem o monólito `Mekano-API` (legado, desativação a confirmar: charter §9). Cada serviço tem repositório, banco, infraestrutura de aplicação e pipeline próprios (RN-050, RN-051), e **a rede e o cluster são compartilhados, criados pelo repositório da OS** (ADR-021); a comunicação é por REST e por eventos. Este documento descreve o **alvo**; as divergências do HEAD congelado estão na §8.

## 1. Technology Stack

| Camada | Tecnologia | Versão / observação |
|---|---|---|
| Backend | Java + Quarkus, Maven multi-módulo hexagonal (`*-domain`, `*-application`, `*-infrastructure`, `*-rest`) | Java 17; Quarkus 3.40.1.1 no OS (demais serviços: versão do `pom.xml`) |
| Frontend | **Não existe** (ADR-006); só API e Swagger | — |
| Banco relacional | PostgreSQL com Flyway e RDS (OS, Billing, Registry, Supplies) | PostgreSQL 16 (RN-051, ADR-009) |
| Banco não relacional | **DynamoDB** (Execution: fila, histórico, outbox) | ADR-009, RN-051 |
| Mensageria | AWS SNS FIFO e SQS FIFO com DLQ, outbox transacional | RN-049, RN-047 |
| Cache | Caffeine local na OS (peças e clientes 60 s, serviços 120 s, OS 30 s) | ADR-008 |
| Pagamentos | Mercado Pago (Orders API, QR dinâmico, webhook) | RN-022, RN-027 |
| Autenticação | JWT EdDSA (Ed25519); **todos os tokens (cliente, equipe e serviço) são emitidos pela função de login do Mekano-Serverless**, que **está no escopo** (repositório canônico; a cópia em `mekano-shared-infra/lambdas/auth` é espelho); os 5 serviços apenas validam. Só a pessoa física faz login, por CPF, pela rota `POST /auth/token` (ADR-020, RN-062); **o perfil do cliente no token é só `cliente`, não editável** (CR-008). A equipe entra com **usuário e senha cadastrados no Registry pelo administrador** (o primeiro administrador nasce do seed, ADR-003) e cada serviço com **identificador e segredo guardados no Secrets Manager** (RN-063, CR-007, CR-008). **Limite de tentativas: 5 erradas, bloqueio de 15 minutos, por CPF ou usuário e por origem** (RN-064, CR-008). Contrato do token em `SECURITY.md` §1.1; rotas e campos de equipe e de serviço (propostos) em `API_CONTRACTS.md` §10 | ADR-017 (substitui a ADR-001), ADR-012, ADR-018, ADR-020, ADR-016, RN-046, RN-062, RN-063 |
| Infraestrutura | Terraform (AWS: rede, cluster EKS, RDS, DynamoDB, SNS, SQS, IAM/IRSA), Kustomize; **a rede e o cluster são criados pelo repositório da OS (Mekano-OS-Service-API) e compartilhados; cada um dos outros 4 serviços faz o deploy nele, com namespace, banco e pipeline próprios** (ADR-021, que ajusta a ADR-019); `mekano-shared-infra`, Mekano-Infrastructure-K8s e Mekano-Infrastructure-Database são **só referência e histórico** | RN-050, ADR-019, ADR-021 |
| CI/CD | GitHub Actions por repositório; imagem no GHCR | RN-050, RN-052 a RN-055 |
| Qualidade | JaCoCo (gate 80%), SonarCloud (gate de qualidade), BDD (Cucumber) no Billing; **80% e SonarCloud valem também para o Mekano-Serverless**; o **repositório de observabilidade** (só Terraform e configuração) **não tem gate de 80%**: o gate é `terraform validate`, formatação, lint e Sonar (§6, CR-008) | RN-052, RN-053, RN-054 |
| Observabilidade | Micrometer/Prometheus, logs JSON com `X-Correlation-Id`, Grafana (dashboards e alertas), Loki (logs) e Alloy (agente); a pilha, no repositório `Mekano-infrastructure-Observability`, **monitora os 5 serviços** (alvo; estado atual em §6.1); **Grafana com senha em segredo, acesso restrito e retenção de 7 dias** para o Prometheus e o Loki (CR-008) | ADR-011, RN-056, CR-006 |

## 2. Architecture Diagram

```mermaid
flowchart LR
    CLI[Cliente] -->|CPF/JWT| LOGIN[Funcao de login Mekano-Serverless]
    LOGIN -. leitura somente leitura, UUID CPF nome status e perfil do cliente, usuarios da equipe, ADR-012 ADR-018 CR-008 .-> REGDB[(Registry PostgreSQL)]
    LOGIN -. tentativas RN-064 proposto .-> TENT[(login_tentativas DynamoDB)]
    LOGIN -. segredos de servico .-> SM[Secrets Manager]
    OBS[Observabilidade Prometheus Grafana Loki Alloy] -. alvo RN-056: monitora os 5 servicos .-> OS
    STAFF[Recepcao Mecanico Almoxarife Admin] --> OS
    CLI --> BIL
    subgraph Produto Mekano
      OS[OS-Service]
      BIL[Billing-Service]
      EXE[Execution-Service]
      REG[Registry-Service]
      SUP[Supplies-Service]
    end
    OS --> OSDB[(OS PostgreSQL)]
    BIL --> BILDB[(Billing PostgreSQL)]
    EXE --> EXEDB[(Execution DynamoDB)]
    REG --> REGDB
    SUP --> SUPDB[(Supplies PostgreSQL)]
    OS -->|REST GET catalogo| REG
    SUP -->|REST batch de pecas| REG
    REG -->|REST OS nao encerradas| OS
    BIL -->|REST telefone do cliente| REG
    BIL -->|WhatsApp| EVO[Evolution API implantada pelo repositorio do Billing]
    EXE -->|REST comandos de status| OS
    BIL <-->|webhook e Orders API| MP[Mercado Pago]
    OS ==>|SNS os-events.fifo| BIL
    OS ==>|SNS os-events.fifo| EXE
    OS ==>|SNS os-events.fifo| SUP
    BIL ==>|SQS os-inbound.fifo| OS
    EXE ==>|SQS os-inbound.fifo| OS
    SUP ==>|SQS os-inbound.fifo| OS
```

Fluxo de eventos (setas duplas): OS publica no tópico; Billing, Execution e **Supplies** (recusa de reserva, CR-003) escrevem na fila de entrada da OS; **Supplies** consome os eventos da OS, inclusive o pedido de reserva de peças (RN-011, RN-036; a OS **não** chama mais o Supplies por REST). O Registry não usa eventos. O Billing envia os avisos por WhatsApp, pela Evolution API (RN-028, RN-061); a falha de envio **não desfaz** o fato de negócio e é tratada dentro do Billing (§5.5, CR-004). Na recusa de reserva (RN-043, CR-004), a OS publica no tópico o pedido para refazer o orçamento (`RefazerOrcamentoSolicitado`, nome proposto), que o Billing consome.

## 3. Patterns

- **Hexagonal por serviço** (domínio sem dependência de infraestrutura).
- **Saga coreografada** por eventos, sem orquestrador central, com compensação por etapa (RN-049, ADR-010). A escolha e a justificativa devem constar no **README de cada serviço**: acoplamento menor, rastreio do fluxo por eventos e por correlação; já adotada por OS e Execution. Registry e Supplies atualizam a documentação "sem saga".
- **Transactional Outbox** no produtor e **consumidor idempotente** (`processed_events` gravado na mesma transação), entrega *at-least-once*, `MessageGroupId = osUuid` (ordem por OS). No Execution o outbox usa `TransactWriteItems` do DynamoDB.
- **Referência lógica por UUID** entre serviços; nenhuma FK nem acesso cruzado a bancos (RN-051). Única exceção: a função de login lê o Registry, com credencial somente leitura: do cadastro de clientes, UUID, CPF, nome, status e **perfil** (sempre `cliente`, RN-062; ADR-012, ampliada pela ADR-018; `DATA_MODEL.md` §2.3.4), e, para o login da equipe, as colunas de login de `usuarios_equipe` (RN-063; `DATA_MODEL.md` §2.3.5). **Decisão da CR-008:** a exceção da ADR-012 se estende a `usuarios_equipe`, com a mesma credencial somente leitura. O contador de tentativas de login (RN-064) fica em DynamoDB próprio da função (proposto, `DATA_MODEL.md` §2.6), não no Registry.
- **Estado inválido é 409** (ADR-004); `problem+json`.
- **Resiliência:** Fault Tolerance (timeout 3 s, retry) nos clientes REST; **aviso por WhatsApp com registro e reenvio, sem desfazer o fato de negócio** (§5.5, RN-028); reserva de peças aplicada pelo Supplies de forma atômica por evento (RN-010, RN-011); reenvio manual de finalização (RN-008).
- **Estratégia legado:** Strangler: serviços novos substituem o monólito; sem migração de dados (ADR-005).

## 4. Modules

| Serviço | Responsabilidade | Banco | Depende de (REST) | Publica | Consome |
|---|---|---|---|---|---|
| OS | Ciclo de vida da OS, itens, histórico de status, cancelamento, entrega | PostgreSQL | Registry (cliente, veículo, peça, serviço) | `OrdemDeServicoCriada`, `DiagnosticoFinalizado`, `OSExecucaoIniciada`, `ReservaPecasSolicitada` (nome proposto), `OSFinalizada`, `OSCancelada`, `OSEntregue`, `OsTransitioned`, `RefazerOrcamentoSolicitado` (nome proposto, CR-004) | `OrcamentoGerado`, `OrcamentoAprovado/Reprovado/Expirado`, `PagamentoConfirmado`, `PagamentoEstornado`, `CobrancaFalhou`, `ExecucaoFinalizada`, `ReservaPecasRecusada` (proposto; volta a OS a Aguardando aprovação, ou só o adendo a pendente, RN-043) |
| Billing | Orçamento, adendo (emitido a pedido do mecânico), pagamento, Mercado Pago, cobrança automática, **avisos por WhatsApp** com registro e reenvio (RN-028), **refaz o orçamento na recusa de reserva** (RN-043) e informa `entregaLiberada` no pagamento confirmado (RN-059); **implanta a Evolution API** no seu repositório (RN-028, CR-007; §6.2) | PostgreSQL | Mercado Pago; Evolution API (WhatsApp); OS (validar existência, token de serviço); Registry (telefone do cliente, token de serviço) | `OrcamentoGerado`, `OrcamentoAprovado/Reprovado/Expirado`, `PagamentoConfirmado` (com `entregaLiberada`, proposto), `PagamentoEstornado`, `CobrancaFalhou` | `DiagnosticoFinalizado`, `OSFinalizada`, `OSCancelada`, `RefazerOrcamentoSolicitado` (proposto, CR-004) |
| Execution | Fila de execução e produção (**fora da fila: `FINALIZACAO_SOLICITADA`, `FALHA_FINALIZACAO`, finalizadas e entregues**, RN-013, CR-007), pausa, histórico, finalização; **tira a OS da fila** quando ela volta a Aguardando aprovação e **a recria na reaprovação** (RN-043, CR-004) | DynamoDB | OS (comandos de status) | `ExecucaoFinalizada` | `OrdemDeServicoCriada`, `OsTransitioned`, `OSExecucaoIniciada`, `OSFinalizada`, `OSCancelada` |
| Registry | Cadastros: clientes (só pessoa física, CPF; telefone obrigatório; **perfil `cliente`, valor único e não editável**, RN-062), **usuários da equipe** (usuário e senha com hash, **cadastrados pelo administrador**; primeiro administrador no seed, RN-063, CR-008), veículos, serviços, peças; correção de CPF | PostgreSQL | OS (existência de OS não encerrada antes de excluir) | nenhum | nenhum |
| Supplies | Estoque, reserva (inclusive pendente), mínimo, requisição de compra, NF de entrada | PostgreSQL | Registry (lote de peças) | `ReservaPecasRecusada` (nome proposto, em `os-inbound.fifo`, via outbox); abre requisições internamente | `ReservaPecasSolicitada` (proposto), `OSFinalizada`, `OSCancelada`, `OsTransitioned` (só para desfazer a baixa, §5.3) |

## 5. Data Flow

### 5.1 Fluxo principal (caminho feliz)

1. **Abertura (RN-005, RN-006):** recepcionista chama `POST /os`; a OS valida cliente, veículo (pertence ao cliente) e itens no Registry; grava `RECEBIDA` e histórico; publica `OrdemDeServicoCriada`; o Execution admite na fila.
2. **Diagnóstico (RN-016):** o mecânico, via Execution, inicia e finaliza o diagnóstico (o Execution chama a OS por REST). A OS publica `DiagnosticoFinalizado`; o **Billing gera o orçamento** e publica `OrcamentoGerado` (a OS liga o orçamento, RN-012); o **Billing envia o WhatsApp** ao cliente, pela Evolution API, com o telefone obtido no Registry (RN-028, RN-061, CR-003); se o envio falhar, o orçamento continua gerado e o Billing registra o aviso e tenta de novo (§5.5, CR-004).
3. **Aprovação (RN-017, RN-019, RN-011):** o cliente aprova ou reprova. Sem resposta em 72 h o Billing publica `OrcamentoExpirado` e a OS é cancelada. Ao consumir `OrcamentoAprovado`, a OS vai a `AGUARDANDO_EXECUCAO` e **publica o pedido de reserva de peças** (`ReservaPecasSolicitada`, nome proposto); o **Supplies** aplica a reserva de forma atômica (RN-010). Se faltar saldo, a aprovação **é mantida**, a reserva fica **pendente no ledger do Supplies** (disponível negativo) e o Supplies abre requisição de compra pelo faltante (RN-011, RN-044). **Se a peça não existe ou está inativa no Registry, o Supplies recusa a reserva e publica `ReservaPecasRecusada`; a OS volta a `AGUARDANDO_APROVACAO`, o Billing cancela o orçamento aprovado e gera um novo (o prazo de 72 h recomeça), **sem evento de cancelamento para a OS** (RN-018, CR-005), e o Execution tira a OS da fila e a recria na reaprovação, **com `ENTROU_EM` no instante da recriação e a prioridade manual preservada** (§5.2, RN-013, RN-043, CR-004, CR-005).** A requisição segue pendente, aprovada (só o administrador, RN-060) e recebida (RN-044).
4. **Pagamento (RN-022 a RN-027), depois da finalização:** a cobrança nasce ao finalizar a OS (passo 6). O Billing cria o pedido Mercado Pago (QR); webhook com assinatura válida marca `PAGO` e o Billing publica `PagamentoConfirmado`; "em análise" não libera. O pagamento aprovado **libera a entrega** (`statusEntrega`), sem avançar status da OS. Pagamento duplicado é estornado (RN-023). Recusado ou expirado mantém a entrega bloqueada, "aguardando pagamento" (`statusEntrega = NAO_LIBERADA`, sem status novo na OS), avisa a recepção por WhatsApp (número de configuração do Billing) e permite novo pedido (RN-024, RN-025, RN-061). **Regra da entrega (RN-059, CR-003, CR-004):** o **Billing decide** e informa no `PagamentoConfirmado` o campo `entregaLiberada` (nome proposto), e a **OS apenas aplica** o valor, sem consultar o Billing; o campo é `true` só quando o orçamento original **e todos os adendos aprovados** estão pagos; enquanto houver adendo aprovado não pago, `entregaLiberada = false` e a entrega segue bloqueada. A recepção também opera o pagamento manual (RN-046).
5. **Execução (RN-007, RN-013, RN-057):** `iniciar-reparo` chama a OS (`EM_EXECUCAO`). Pausa e retomada são **internas** ao Execution. `finalizar` responde 202 e grava `ExecucaoFinalizada` no outbox; a OS consome, finaliza e publica `OSFinalizada`. **Na fila (RN-013, CR-007, PEND-012):** a prioridade manual vai de 0 a 9 e **9 é a mais alta**; as execuções em `FINALIZACAO_SOLICITADA` e em `FALHA_FINALIZACAO` **ficam fora da fila**, como as finalizadas e as entregues (a OS sai da fila ao pedir a finalização e volta a ela só se a execução for reaberta em `EM_REPARO`, §5.3).
6. **Pós-finalização:** Supplies dá baixa definitiva das peças (RN-036); Billing gera a cobrança automática (se falhar, §5.3); `PagamentoConfirmado` libera a entrega; recepcionista chama `entregar`.
7. **Adendo (RN-020, RN-059):** em execução, o **mecânico pede o adendo** e o **Billing o emite** (`ADENDO`), trazendo **só os itens novos**, com prazo de **72 h contadas da emissão do adendo**. Aprovado, a OS atualiza o escopo (os itens entram com `os_itens.ORCAMENTO_ORIGEM_UUID` = o adendo, CR-005) e o Billing gera a cobrança **do valor do adendo**, sem alterar o pagamento já feito; as peças novas são reservadas pelo mesmo pedido de reserva. Recusado ou expirado, a OS **retira os itens cuja origem é o adendo** e segue o escopo original (a OS **não** é cancelada). Se o Supplies recusar a reserva das peças do adendo, a OS **continua `EM_EXECUCAO`**, só o adendo volta a pendente de aprovação e **o prazo de 72 h do adendo recomeça** (`EXPIRA_EM` recalculado, §5.2, RN-043, RN-059, CR-004, CR-005).

### 5.2 Saga: etapas e compensações

| Etapa (evento ou comando) | Efeito | Compensação (por evento) | RN |
|---|---|---|---|
| `OrdemDeServicoCriada` | Execution admite na fila | `OSCancelada` encerra a execução | RN-009 |
| `DiagnosticoFinalizado` | Billing cria orçamento | `OrcamentoReprovado`/`Expirado` (inicial) cancela a OS | RN-017, RN-019 |
| `OrcamentoAprovado` | OS publica `ReservaPecasSolicitada` (proposto); Supplies reserva (sem saldo: reserva pendente e requisição) | Aplicação atômica no Supplies: falha em um item desfaz os anteriores (RN-010); cancelamento libera reservas (`OSCancelada`) | RN-010, RN-011, RN-036 |
| `ReservaPecasRecusada` (nome proposto) | Supplies recusa a reserva (peça inexistente ou inativa) e desfaz os itens já reservados | **Compensação (CR-003, CR-004).** *Orçamento inicial:* a OS em `AGUARDANDO_EXECUCAO` volta a `AGUARDANDO_APROVACAO`, grava o histórico com perfil `SISTEMA`, publica `OsTransitioned` e `RefazerOrcamentoSolicitado` (nome proposto). *Adendo com a OS `EM_EXECUCAO`:* a OS **continua `EM_EXECUCAO`**, não publica `OsTransitioned` e publica só `RefazerOrcamentoSolicitado` (`tipo = ADENDO`); os itens do adendo saem do escopo até a reaprovação, retirados pela OS pela coluna `os_itens.ORCAMENTO_ORIGEM_UUID` (decidido na CR-005) | RN-043, RN-049, RN-020 |
| `RefazerOrcamentoSolicitado` (nome proposto, publicado pela OS em `os-events.fifo`) | O Billing consome. *Inicial:* **cancela o orçamento aprovado** (`CANCELADO`, substituído) e **gera um novo** com os mesmos itens (`PENDENTE`, **prazo de 72 h recomeça**), publica `OrcamentoGerado` (a OS religa o orçamento, RN-012) e avisa o cliente (RN-028); **o cancelado e substituído não gera evento próprio para a OS** (RN-018, CR-005). *Adendo:* o adendo volta de `APROVADO` a `PENDENTE`, **`EXPIRA_EM` é recalculado como o instante da volta + 72 h** (RN-043, RN-059, CR-005) e o pagamento dele ainda não pago é cancelado; não nasce novo orçamento inicial | Reaprovação pelo cliente: `OrcamentoAprovado` leva a OS de novo a `AGUARDANDO_EXECUCAO` e a OS republica `ReservaPecasSolicitada`; o Execution **recria** a OS na fila (`OsTransitioned` de `AGUARDANDO_APROVACAO` para `AGUARDANDO_EXECUCAO`) com **`ENTROU_EM` = instante da recriação** e a prioridade manual mantida (RN-013, CR-005). Sem resposta em 72 h vale o fluxo normal (`OrcamentoExpirado` cancela a OS; no adendo, a OS retira os itens pela origem) | RN-043, RN-017, RN-059 |
| `PagamentoConfirmado` | O Billing informa `entregaLiberada` (nome proposto) e a OS aplica: entrega liberada só com o original e todos os adendos aprovados pagos (RN-059) | `PagamentoEstornado` bloqueia a entrega de novo até novo pagamento | RN-026 |
| `ExecucaoFinalizada` | OS vai a `FINALIZADA` | Falha de cobrança: ver §5.3 | RN-014 |
| `OSFinalizada` | Supplies baixa; Billing cobra | `CobrancaFalhou` (nome proposto): a OS volta a `EM_EXECUCAO`, o Supplies **desfaz a baixa** e o Execution reabre em `EM_REPARO` (§5.3) | RN-014, CR-001, CR-002 |
| `OSCancelada` em execução | Supplies libera reservas e devolve peças consumidas (`CREDITO`); Billing cancela pedidos ou **estorna o pago**; Execution encerra | Etapa terminal (sem desfazer) | RN-004, RN-009 |

### 5.3 Compensação da falha de cobrança (CR-001, RN-014)

Antes da CR-001, a falha de cobrança "revertia a finalização" por rollback síncrono (herança do legado). Com a Saga coreografada (RN-049, ADR-010), **não há chamada direta entre os serviços**: o Billing publica o evento de falha e a OS compensa.

```mermaid
sequenceDiagram
    participant EXE as Execution
    participant OS as OS-Service
    participant BIL as Billing-Service
    participant SUP as Supplies-Service
    EXE->>OS: ExecucaoFinalizada (os-inbound.fifo)
    OS->>OS: Finaliza OS (status FINALIZADA) e grava historico
    OS-->>BIL: OSFinalizada (os-events.fifo)
    OS-->>SUP: OSFinalizada
    OS-->>EXE: OsTransitioned (FINALIZADA)
    BIL->>BIL: Cobranca automatica falha
    BIL-->>OS: CobrancaFalhou (os-inbound.fifo)
    OS->>OS: Compensacao: volta ao status anterior (STATUS_ANTERIOR do historico)
    OS-->>EXE: OsTransitioned (FINALIZADA para EM_EXECUCAO)
    OS-->>SUP: OsTransitioned (FINALIZADA para EM_EXECUCAO)
    EXE->>EXE: Reabre a execucao em EM_REPARO
    SUP->>SUP: Desfaz a baixa de pecas (volta a reserva)
```

Decisão da CR-002 (RN-014): ao voltar a OS, **a baixa de peças é desfeita e a execução reabre em Em reparo**. Mecanismo **proposto** (não decidido pelo operador): o Supplies e o Execution reagem ao `OsTransitioned` com `statusAnterior = FINALIZADA`; o Supplies reverte cada `CONSUMO` com `CREDITO` (`ORIGEM = EXTERNO`) seguido de `RESERVA`, devolvendo a peça ao estado reservado; o Execution volta a `EM_REPARO` com origem `RECONCILIACAO` e a OS reaparece na fila em Em execução. Como a OS pode finalizar mais de uma vez, as chaves de idempotência do consumo e do desfazer incluem o `eventId` do `OSFinalizada` (proposto).

Pontos de projeto: (a) a OS usa `os_status_historico.STATUS_ANTERIOR` para saber o status a restaurar; (b) a compensação é idempotente por `eventId` e só vale se a OS ainda está `FINALIZADA` (não reverte OS `ENTREGUE`, guarda de estado); (c) o Execution reconcilia o próprio estado por `OsTransitioned`; (d) o resultado para o cliente permanece o mesmo da regra original; (e) a falha repetida gera novos `CobrancaFalhou`, por isso o outbox do Billing não tem unicidade por tipo e agregado (`DATA_MODEL.md` §2.2.5).

### 5.4 Entrega, duplicidade e falhas de mensagem

- Reenvio de `ExecucaoFinalizada` (mesmo `eventId`) **não é perdido nem tratado como duplicado** enquanto o primeiro processamento não concluir (RN-008).
- Mensagem inválida: DLQ direta com registro (RN-047). Falha definitiva (outbox `FAILED`, DLQ com mensagem válida): alerta e métrica (RN-048).
- Consumo transacional: negócio, `processed_events` e saída de outbox no mesmo commit (decisão técnica direta, REQUIREMENTS §10); prazos em UTC; limites de texto na OS; travamento de linhas do outbox (`FOR UPDATE SKIP LOCKED`).

### 5.5 Falha no envio do aviso por WhatsApp (RN-028, CR-004, CR-005)

A falha no envio **não desfaz o fato de negócio** (orçamento gerado, aprovado ou expirado, pagamento confirmado ou recusado): o evento já foi gravado e publicado. O aviso é um efeito do Billing, tratado assim:

1. **Registro:** ao reagir ao evento, o Billing grava o aviso (`avisos_whatsapp`, nome proposto, `DATA_MODEL.md` §2.2.7) com destinatário, evento de origem e status `PENDENTE`. O registro **não guarda o telefone**: o do cliente é consultado no Registry a cada tentativa (RN-061) e o da recepção vem da configuração do Billing.
2. **Reenvio (decidido na CR-005):** se a Evolution API ou a consulta ao Registry falhar, o aviso fica `FALHA` com `TENTATIVAS` (reenvios feitos) e `ULTIMO_ERRO`, e um job do Billing **reenvia até 3 vezes, após 1, 5 e 15 minutos** (`PROXIMA_TENTATIVA_EM`; os intervalos são configuração do Billing, com esses valores como padrão).
3. **Alerta:** persistindo a falha depois do 3º reenvio, o aviso vai a `FALHA_DEFINITIVA` e o Billing gera **alerta e métrica** (RN-048). Nenhuma compensação de negócio é disparada.

### 5.6 Requisição de compra por estoque mínimo (RN-038, CR-005)

A cada movimentação, o Supplies reavalia o estoque da peça. Se `DISPONIVEL < ESTOQUE_MINIMO`, com `ESTOQUE_MINIMO > 0` e peça ativa, abre a requisição `ESTOQUE_MINIMO` **somente se não houver uma pendente (`ABERTA` ou `ENVIADA`) para a peça**. O serviço verifica antes de abrir e, na corrida entre duas movimentações, o **índice único parcial** `ux_requisicoes_minimo_pendente` (proposto, `DATA_MODEL.md` §2.4.3) recusa a segunda, tratada como "já há pendente": não abre outra e **não devolve erro** à movimentação. A requisição de `ORDEM_SERVICO` (RN-044) não entra nessa regra.

## 6. Qualidade, entrega e observabilidade (RN-050 a RN-056)

| RN | Requisito | Estado atual (HEAD) | Alvo |
|---|---|---|---|
| RN-050 | Repo, Terraform, manifestos K8s e deploy automático por serviço; **rede e cluster compartilhados, criados pelo repositório da OS** (CR-008, ADR-021) | OS e Billing têm `cd.yml` e `k8s/`; Registry e Supplies só Terraform; Execution só CI e **nenhuma infraestrutura em qualquer repositório** | `cd.yml` + `k8s/` em Execution, Registry e Supplies; Terraform de banco e de DynamoDB no Execution; fila de entrada do Execution e do Supplies em Terraform. **O repositório da OS cria a rede e o cluster compartilhados; Billing, Execution, Registry e Supplies fazem o deploy nele, com namespace, banco e pipeline próprios** (ADR-021, `meetings/2026-12-19-12.md`); a infraestrutura de aplicação do Execution (tabela DynamoDB, fila, permissões, manifestos) é criada no repositório do Execution. O `mekano-shared-infra`, o Mekano-Infrastructure-K8s e o Mekano-Infrastructure-Database ficam **só como referência e histórico** (§7). **Dependência de ordem:** sem o cluster da OS, os outros 4 serviços não fazem deploy (§7) |
| RN-051 | Banco próprio, SQL e NoSQL | Tudo PostgreSQL | Execution em DynamoDB (ADR-009) |
| RN-052 | Cobertura mínima de 80%, CI falha abaixo; evidência versionada no README; **vale também para o Mekano-Serverless** (CR-007). **No repositório de observabilidade o gate é outro** (CR-008) | Gate só no OS; sem evidência versionada | Gate JaCoCo (ou o equivalente da stack) nos 5 serviços e no Mekano-Serverless; relatório ou badge no README de cada repositório. **Repositório de observabilidade** (só Terraform e configuração): sem cobertura; o CI falha se falhar `terraform validate`, a formatação (`terraform fmt -check`), o lint ou o Sonar (CR-008; L-04 resolvida em `quality/TEST_STRATEGY.md`) |
| RN-053 | SonarCloud com gate de qualidade no CI, **nos 5 serviços, no Mekano-Serverless e no repositório de observabilidade** (CR-007) | Ausente (workflow do legado em `.json` inoperante) | `sonar` em todos os CIs; `SONAR_TOKEN` por repositório |
| RN-054 | BDD executável no fluxo de orçamento e pagamento | Gherkin só em markdown no Billing | Cucumber no Billing cobrindo orçamento, aprovação, pagamento e webhook (cenários base em `ACCEPTANCE_CRITERIA.md`) |
| RN-055 | `main` exige PR, CI verde (build, testes, cobertura, Sonar) e 1 aprovação | Ruleset sem `required_status_checks` | Ruleset com checks obrigatórios e 1 aprovação; `CODEOWNERS` |
| RN-056 | Métricas, logs JSON, correlation id; Prometheus e Grafana; pilha (Prometheus, Grafana, Loki, Alloy) monitorando os 5 serviços; **senha do Grafana em segredo, senha exposta trocada, acesso restrito e retenção de 7 dias** (CR-008) | Billing sem métricas; logs JSON só em OS e Supplies (prod); correlation id só no legado; **a pilha raspa só o monólito**; Grafana público com senha padrão versionada; sem volume nem retenção (§6.1) | Todos expõem `/q/metrics`, logs JSON e `X-Correlation-Id`; a pilha raspa e recebe logs dos 5 serviços, com painéis e alertas por serviço (CR-006); Grafana com senha em segredo fora do repositório, acesso restrito e **retenção de 7 dias** no Prometheus e no Loki (CR-008) |

A pilha central de observabilidade está no repositório `Mekano-infrastructure-Observability`, que passa a fazer parte do produto (RN-056, CR-006; verificada em `reverse/Observability/`). OS: a branch padrão é `develop` e o CD dispara em `main` (alinhar).

### 6.1 Observabilidade: estado atual e alvo (RN-056, CR-006)

| Aspecto | Estado atual (HEAD `Mekano-infrastructure-Observability @ 7ca89b9`) | Alvo (RN-056) |
|---|---|---|
| Métricas | O Prometheus raspa **só o monólito** (`/q/metrics`); nenhum dos 5 serviços tem alvo | Alvo de raspagem para OS, Billing, Execution, Registry e Supplies |
| Painéis | 4 painéis do legado, com métricas `os_*` do monólito | Painéis por serviço (e visão do fluxo por correlação) |
| Alertas | 5 alertas por e-mail, do legado, com `noDataState: OK` (a ausência de dados passa como saudável) | Alertas por serviço, inclusive a falha definitiva de processamento (RN-048); ausência de dados deve alertar |
| Logs | Loki recebe logs do cluster pelo Alloy; sem correlation id em painel ou alerta | Logs JSON dos 5 serviços com rótulo de serviço e `X-Correlation-Id` |
| Acesso ao Grafana | Público, com **senha de administrador padrão versionada** | **Senha em segredo fora do repositório** (Secrets Manager ou Secret K8s); **senha exposta trocada** (a versionada é tratada como comprometida); **acesso restrito**, sem exposição pública (CR-008, RN-056) |
| Persistência | Prometheus e Loki sem volume persistente | Volume persistente e **retenção de 7 dias** para o Prometheus e para o Loki (CR-008, RN-056); como configurar (flags e limites de armazenamento) é decisão da task |

Referência: D-67, O-01 a O-04. O aceite de padrões inseguros de demonstração (ADR-003, ADR-007) **não cobre** o Grafana público e a senha padrão (O-04): a CR-008 manda **corrigir** (senha em segredo, senha exposta trocada, acesso restrito; `SECURITY.md` §6) e fixa a **retenção em 7 dias** (§9.2 item 15, resolvido). **Qualidade:** o repositório de observabilidade tem SonarCloud (RN-053), mas **não tem gate de cobertura de 80%**: como é só Terraform e configuração, o gate é `terraform validate`, formatação, lint e Sonar (RN-052, CR-008; §9.2 item 13, resolvido).

### 6.2 Evolution API (RN-028, CR-007)

A **Evolution API é implantada pelo repositório do Billing** (ADR-019: cada serviço provisiona a sua infraestrutura), com a **instância `mekano`** e a **chave em segredo** (Secrets Manager ou Secret K8s; nunca no repositório). Os **manifestos são reaproveitados por cópia** de `Mekano-Infrastructure-K8s` (`k8s/evolution*.yaml`, repositório arquivado e só de referência), **com o volume persistente da sessão** do WhatsApp (hoje volume EBS gp3 criptografado com driver EBS CSI e IRSA, CAND-K8S-008). O Billing a chama pela URL interna do cluster; o endpoint exato e a configuração da chamada ficam no Billing. **Banco (decidido na CR-008, RN-028):** a Evolution API usa um **schema próprio no banco PostgreSQL do Billing** (nome proposto `evolution_api`, usuário de banco dedicado, URL de conexão em segredo; `DATA_MODEL.md` §2.2.8). No repositório K8s arquivado ela usava o RDS do monólito: só referência. O Billing não acessa as tabelas dela, e ela não acessa as de negócio do Billing.

## 7. Infraestrutura por serviço (resumo)

| Serviço | Terraform banco | Terraform app (IAM, filas) | K8s e deploy | Observação |
|---|---|---|---|---|
| OS | RDS | SNS, SQS, IRSA | sim | **Cria a rede e o cluster EKS compartilhados** (ADR-021; os outros 4 serviços dependem dele para o deploy). Fila `os-inbound.fifo` e DLQ; índices em `os_itens` por `REFERENCIA_UUID` (RN-031, decisão técnica) e por `ORCAMENTO_ORIGEM_UUID` (RN-020, CR-005) |
| Billing | RDS | fila `billing-os-events`, IRSA | sim | Filtro de assinatura só com `DiagnosticoFinalizado`; incluir `OSFinalizada`, `OSCancelada` e `RefazerOrcamentoSolicitado` (proposto, CR-004). Deploy no cluster da OS, namespace próprio (ADR-021). **Também implanta a Evolution API** (instância `mekano`, chave em segredo, manifestos copiados de `k8s/evolution*.yaml` do repositório K8s arquivado, volume persistente da sessão, **schema próprio no banco do Billing**; §6.2, CR-007, CR-008) |
| Execution | **ausente** | **ausente** | **ausente** | Criar DynamoDB (4 tabelas), IAM e fila de entrada **no repositório do Execution** (hoje inexistente em qualquer repositório: D-66); deploy no cluster da OS, namespace próprio (ADR-021) |
| Registry | RDS | IRSA | **ausente** | Sem mensageria. Deploy no cluster da OS, namespace próprio (ADR-021). **Cadastro de usuários da equipe** e **seed do primeiro administrador** (RN-063, CR-008); coluna de perfil do cliente com CHECK de valor único (RN-062) |
| Supplies | RDS | IRSA (consumo de `supplies-os-events.fifo` e **`sqs:SendMessage` em `os-inbound.fifo`**, CR-003) | **ausente** | Criar fila `supplies-os-events.fifo`, permissão de consumo e de envio à fila de entrada da OS; deploy no cluster da OS, namespace próprio (ADR-021) |
| Mekano-Serverless (função de login) | Leitura do banco do Registry (sem banco relacional próprio); **DynamoDB `login_tentativas`** (RN-064, proposto) | Função, gateway, IAM, **Secrets Manager** (chave pública do JWT, segredos de serviço e segredo do HMAC das tentativas, propostos) | pipeline próprio | Já tem CI e IaC próprios; passa a provisionar também o que a função precisa (rota `POST /auth/token`, rotas de equipe e de serviço propostas, tabela de tentativas). **A função precisa alcançar o RDS do Registry** (rede): se roda na VPC compartilhada criada pela OS, depende do repositório da OS (ADR-021; §9.2 item 19) |
| Observabilidade | — | Terraform da pilha | pipeline próprio | Repositório `Mekano-infrastructure-Observability`; **SonarCloud** (RN-053) e, no lugar da cobertura de 80%, **`terraform validate`, formatação e lint** (RN-052, CR-008); Grafana com senha em segredo e acesso restrito, retenção de 7 dias (RN-056, CR-008). Se a pilha roda no cluster compartilhado da OS: §9.2 item 19 |

**Rede e cluster compartilhados (decidido, ADR-021, CR-008; ajusta a ADR-019).** O **repositório da OS (Mekano-OS-Service-API) cria a rede e o cluster** (EKS) e os compartilha; cada um dos outros 4 serviços **faz o deploy nesse cluster**, com **namespace, banco e pipeline próprios** e a sua infraestrutura de aplicação (filas, IAM, banco) no seu repositório. **A task de rede e cluster fica só na OS**; nos demais serviços a task vira deploy e namespace. **Consequência (ADR-021):** os 4 serviços passam a depender do repositório da OS para a rede e o cluster, o que acopla a **ordem de implantação** (a OS primeiro; `delivery/HANDOVER_LOG.md`). Como os serviços consomem o cluster criado pela OS (identificadores da rede, do cluster e do provedor OIDC): **por tags e nomes, sem SSM nem parâmetros publicados (CR-009)**: VPC pela tag `Name=mekano-vpc`; sub-redes pelas tags `kubernetes.io/role/internal-elb=1` (privadas) e `kubernetes.io/role/elb=1` (públicas); cluster `mekano-eks` por data sources do EKS e do provedor OIDC; tag `kubernetes.io/cluster/mekano-eks=shared`. As stacks `network` e `cluster` são separadas no repositório da OS, com os workflows `infra-shared.yml` (manual, OIDC, sem destroy) e `terraform-validate.yml`. O produto tem **um único ambiente na AWS** (ADR-023) e o **endpoint público do EKS fica aberto a 0.0.0.0/0 como risco aceito** (ADR-022, `SECURITY.md` §6).

**Repositórios de infraestrutura compartilhada (decidido, ADR-019, PEND-010, CR-007; ajustado pela ADR-021).** Cada repositório de serviço **provisiona a sua infraestrutura de aplicação e o seu banco** (RN-050, RN-051); a rede e o cluster são a exceção, criados pela OS e compartilhados (ADR-021). O `mekano-shared-infra` (rede, cluster e filas compartilhados; hoje 4 das 8 stacks ativas, com uma stack por serviço dentro dele) e os repositórios arquivados `Mekano-Infrastructure-K8s` e `Mekano-Infrastructure-Database` (infra única do monólito, com RDS único) servem **só de referência e de histórico**: o que houver de útil (por exemplo, os manifestos da Evolution API) é **reaproveitado por cópia**. As **tasks de infraestrutura ficam em cada serviço**. A **branch canônica do `mekano-shared-infra` deixa de importar** (ADR-019). Consequências a tratar nas tasks: o que hoje depende do `mekano-shared-infra` (chave pública do JWT em Secrets Manager, role OIDC do GitHub Actions) passa a ser provisionado pelos repositórios dos serviços (a rede e o cluster, pela OS); a dúvida do §9.2 item 16 (cluster por serviço ou compartilhado) foi **resolvida pela ADR-021**.

## 8. Divergências relevantes (código x alvo)

Resumo das de maior efeito; o catálogo completo é `reverse/DIVERGENCIAS_CONSOLIDADO.md`.

| Tema | Código no HEAD | Alvo | Ref. |
|---|---|---|---|
| Finalização pelo Execution | A OS descarta `ExecucaoFinalizada`; sem baixa de peças nem cobrança | A OS consome o evento, finaliza e publica `OSFinalizada` | RN-007; D-05, C-08 |
| Falha de cobrança | Falha do Billing não reverte a OS | `CobrancaFalhou` e compensação | RN-014; D-05, D-11 |
| Eventos do Billing | Nenhum publicado (sem relay); `PagamentoConfirmado` tem contrato diferente | Relay do outbox e contrato único | RN-029; C-04 |
| Billing consome a OS | Sem consumidor; filtro só `DiagnosticoFinalizado` | Consome `DiagnosticoFinalizado`, `OSFinalizada`, `OSCancelada` | RN-016, RN-029; C-05 |
| Expiração de 72 h | Sem job, `EXPIRADO` inalcançável | Job de expiração e evento | RN-017; D-07 |
| Cancelamento em execução | OS proíbe (422) | Permitido, com compensação | RN-001, RN-004; D-01 |
| Cancelada para Entregue | `CANCELADA` é terminal | Passa a `ENTREGUE`, **sem exigir liberação de pagamento** (CR-005) | RN-003; D-02 |
| Reserva sem saldo | Supplies aceita sem requisição; OS espera 409 | Mantém aprovação; a OS pede a reserva por evento; o Supplies guarda a reserva pendente e abre requisição | RN-011; D-13 |
| Baixa e liberação | OS chama consumo na finalização | Supplies reage a eventos da OS | RN-036; D-14 |
| Estoque mínimo | Supplies usa `<=` e mínimo só no seed; sem gatilho | `<`, mínimo pela API, requisição automática, **no máximo uma pendente por peça** (CR-005) | RN-038, ADR-014; D-17, D-18 |
| NF por requisição | Sem unicidade | Uma NF ativa por requisição | RN-040; D-20 |
| Exclusão no Registry | Sem checar OS | 409 com OS pendente | RN-031; D-23 |
| Cliente PJ | Só CPF (a CR-002 previa CNPJ; o código de Registry e Supplies que usar CNPJ ou tipo de pessoa deve ser removido, ADR-016) | **Só CPF** (pessoa física), validado e único; sem CNPJ de cliente nem de fornecedor | RN-030, RN-058, ADR-016; D-25 |
| Autorização | Nenhum endpoint protegido; sem token de serviço; `GET /os/{id}/status` público | Perfis, token de serviço, tokens emitidos pela função de login (Mekano-Serverless, RN-062, RN-063) e status autenticado | RN-046; D-26, C-12 |
| Notificações | Nenhum serviço envia | Billing envia **WhatsApp** (Evolution API) ao cliente e à recepção; falha de envio registra, reenvia e alerta, sem desfazer o fato de negócio (CR-004) | RN-028, RN-024; D-27 |
| Telefone do cliente | Opcional no cadastro, sem formato | Obrigatório, 10 ou 11 dígitos com DDD e sem DDI; o Billing o consulta no Registry e acrescenta 55 ao enviar | RN-061 |
| Recusa de reserva de peça | Sem tratamento | `ReservaPecasRecusada` devolve a OS a Aguardando aprovação, o Billing refaz o orçamento e o Execution tira a OS da fila e a recria na reaprovação; no adendo, só o adendo volta a pendente (CR-004) | RN-043 |
| Entrega com adendos | Pagamento do orçamento libera | Só com o original e todos os adendos aprovados pagos; o Billing informa `entregaLiberada` e a OS aplica | RN-059 |
| Banco do Execution | PostgreSQL | DynamoDB | RN-051; ADR-009 |
| Código HTTP de estado | 422 em OS, Execution e Billing | 409 | ADR-004 |
| Mensageria Supplies, Registry e Execution (infra) | Sem fila no Terraform | Filas e IAM versionados | RN-050 |
| Escopo do login | ADR-001: função externa, fora do escopo; código, CI e IaC existem no Mekano-Serverless e há cópia idêntica em `mekano-shared-infra/lambdas/auth` | Login no escopo; Mekano-Serverless canônico, cópia é espelho | RN-062, ADR-017; D-62 |
| Claims do token do cliente | `iss`=`aud`=`mekano-api`, `sub`=UUID, `name`, `groups=["cliente"]`, `jti`, 900 s; sem `clienteUuid` nem perfil `CLIENTE` | O que o código emite (os specs deixam de esperar `clienteUuid` e `CLIENTE`) | RN-062, ADR-017; D-63 |
| Banco lido pelo login | A função procura o RDS `mekano-<env>` do monólito e a view `auth_customer_view`, que só existe no legado (migration V40); a credencial vem de GitHub Secrets e vai em texto para a configuração da Lambda, sem prova de usuário somente leitura | Ler o cadastro de clientes do banco do Registry, com credencial somente leitura (ADR-012, ADR-018) | RN-062; D-61 |
| Dados lidos pelo login | Lê `display_name`, `status` e `roles` além de UUID e CPF e grava o nome no token | UUID, CPF, nome, status e **perfil** (ADR-018; RN-062, CR-008: o perfil é só `cliente`, não editável); o cadastro de clientes do Registry **precisa da coluna de perfil** (nome proposto `PERFIS`, com CHECK de valor único, `DATA_MODEL.md` §2.3.4) | ADR-018, RN-062; D-60 |
| Tentativas de login | Sem limite; só o gateway poderia limitar | 5 tentativas erradas bloqueiam por 15 minutos, por CPF ou usuário e por origem, com contador em DynamoDB da função (proposto) | RN-064; D-60 a D-64 |
| Rota do login | `POST /auth/token` (README do Mekano-Serverless e gateway do repo K8s) × `POST /api/auth/token` (gateway do `mekano-shared-infra`) | **`POST /auth/token`** (decidido, ADR-020, CR-007); o gateway do `mekano-shared-infra` (`/api/auth/token`) é só referência | RN-062; PEND-SLS-007, PEND-011 |
| Tokens de equipe e de serviço | A função só emite token de cliente; o authorizer previsto no gateway não existe; o gateway do repo K8s não tem authorizer | A mesma função emite os três tipos (RN-063): **equipe com usuário e senha cadastrados no Registry; serviço com identificador e segredo no Secrets Manager** (CR-007, PEND-009); rotas e campos propostos em `API_CONTRACTS.md` §10.2 | RN-046, RN-063; D-64 |
| Infraestrutura e banco por serviço | Nenhuma infra do Execution em qualquer repositório; K8s e Database (arquivados) servem só ao monólito; `mekano-shared-infra` com 4 de 8 stacks ativas | Infra de aplicação e banco próprios em cada repositório de serviço; **rede e cluster compartilhados, criados pelo repositório da OS** (ADR-021, que ajusta a ADR-019); `mekano-shared-infra`, K8s e Database **só referência e histórico** | RN-050, RN-051; D-65, D-66 |
| Prioridade e estados na fila do Execution | Ordem de prioridade e posição de `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` sem definição | **9 é a prioridade mais alta**; `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` **fora da fila** (PEND-012, CR-007) | RN-013 |
| Evolution API | Roda no cluster do repositório K8s (arquivado), junto do monólito, com o RDS do monólito | Implantada pelo repositório do Billing no cluster compartilhado, instância `mekano`, chave em segredo, manifestos copiados, volume persistente da sessão, **schema próprio no banco do Billing** (PEND-013, CR-007, CR-008) | RN-028 |
| Cobertura e SonarCloud fora dos serviços | Mekano-Serverless e observabilidade fora das RN-052 e RN-053 | RN-052 (80%) vale também para o Mekano-Serverless e RN-053 (Sonar) para os dois; **o repositório de observabilidade não tem 80%**: valida Terraform, formatação e lint, mais o Sonar (CR-008) | RN-052, RN-053 |
| `POST /internal/estoque/movimentos` | Sem chamador entre serviços depois da reserva por evento | **Mantido para uso operacional do almoxarife**, sem chamador entre serviços (PEND-014a, CR-007); a baixa manual é só do almoxarife (RN-037 prevalece) | RN-037, RN-010, RN-011 |
| Observabilidade | Raspa só o monólito; alertas com `noDataState: OK`; sem correlation id; Grafana público com senha padrão versionada; sem retenção definida | Monitora os 5 serviços, com painéis, alertas e correlation id (§6.1); Grafana com senha em segredo, senha exposta trocada e acesso restrito; retenção de 7 dias no Prometheus e no Loki (CR-008) | RN-056, CR-006, CR-008; D-67 |

## 9. Decisões da CR-002 a CR-009 e pontos ainda em aberto

A **CR-009** (RN-050; ADR-022 e ADR-023) registra a descoberta da rede e do cluster por tags e nomes, o ambiente único e o endpoint do EKS aberto como risco aceito; suas decisões são os itens 58 a 60 da §9.1. Não abre nem fecha itens da §9.2; o item 19 segue em aberto.

A **CR-008** (`meetings/2026-12-19-12.md`; ADR-021 e RN-064 nova) respondeu às dúvidas técnicas deixadas pela CR-007; suas decisões são os itens 51 a 57 da §9.1. **Resolveu os itens 12, 13, 14, 15 e 16 da §9.2** (números mantidos, sem renumerar); os pontos novos são os itens 17 a 19 e a §9.3.

A **CR-007** (`meetings/2026-12-19-11.md`; ADR-019 e ADR-020) resolveu as PEND-009 a PEND-014 e estendeu a qualidade (RN-052, RN-053) ao Mekano-Serverless e ao repositório de observabilidade; suas decisões são os itens 43 a 50 da §9.1. Os itens 1, 3, 5, 6, 7, 8, 9, 10 e 11 da §9.2 foram resolvidos (números mantidos, sem renumerar); o item 12 ficou aberto como lacuna técnica e os itens 13 a 16 eram novos; **todos foram resolvidos pela CR-008** (acima).

A **CR-006** (`meetings/2026-12-19-10.md`) trouxe o login por CPF e a observabilidade dos 5 serviços para o escopo; suas decisões são os itens 37 a 42 da §9.1, e os pontos em aberto novos, os itens 9 a 12 da §9.2.

As 14 perguntas abertas na primeira tradução foram respondidas pelo operador (`meetings/2026-12-19-05.md`), incorporadas ao REQUIREMENTS pela **CR-002**. As dúvidas seguintes foram respondidas em `meetings/2026-12-19-06.md` e `2026-12-19-07.md`, registradas na **CR-003** e na **ADR-016** (que substitui a ADR-015) e acrescentadas à §9.1 (itens 15 a 22). Elas deixam de ser perguntas e passam a ser decisões. As 6 dúvidas abertas pela atualização da CR-003 foram respondidas em `meetings/2026-12-19-08.md`, registradas na **CR-004** e acrescentadas à §9.1 (itens 23 a 28). As premissas e dúvidas levantadas na geração dos documentos técnicos e das features foram respondidas em `meetings/2026-12-19-09.md`, registradas na **CR-005** e acrescentadas à §9.1 (itens 29 a 36). Nomes marcados como **proposto** (eventos, filas, rotas, colunas) são escolha desta tradução, não do operador.

### 9.1 Decisões

| # | Tema | Decisão | RN, CR e ADR | Onde está refletida |
|---|---|---|---|---|
| 1 | Prazo do adendo | 72 h contadas da **emissão do adendo** | RN-059, CR-002 | `DATA_MODEL.md` §2.2.1; §5.1 passo 7 |
| 2 | Conteúdo do adendo | Só os **itens novos**; a cobrança é o valor do próprio adendo | RN-059, CR-002 | `DATA_MODEL.md` §2.2.3; `API_CONTRACTS.md` §2.5 |
| 3 | Falha de cobrança | Desfaz a baixa de peças e reabre a execução em **Em reparo** | RN-014, CR-001, CR-002 | §5.3; `API_CONTRACTS.md` §6.3 |
| 4 | `AGUARDANDO_EXECUCAO` | Faz parte do ciclo e da fila, **abaixo de Em execução** | RN-013, CR-002 | `DATA_MODEL.md` §2.1.1 e §2.5.1; `API_CONTRACTS.md` §1.3, §3.7, §8 |
| 4b | Prioridade manual 0 a 9 | **Continua**, dentro do status e antes da data; **9 é a mais alta** (decidido na CR-007, item 46) | RN-013, CR-002, CR-007 | `DATA_MODEL.md` §2.5.1 |
| 4c | "Aguardando pagamento" | Estado da entrega (`statusEntrega = NAO_LIBERADA`), **sem status novo** da OS | RN-024, CR-002 | `DATA_MODEL.md` §2.1.1; §5.1 passo 4 |
| 5 | Requisição de compra | Sequência **pendente, aprovada, recebida** | RN-044, RN-060, CR-002 | `DATA_MODEL.md` §2.4.3; `API_CONTRACTS.md` §5.6 |
| 6 | Reserva pendente | O **Supplies guarda**, no ledger, e a recebe **por evento** da OS (não mais REST) | RN-011, CR-002 | §5.1 passo 3; `DATA_MODEL.md` §2.4.1; `API_CONTRACTS.md` §6.2 e §7 |
| 7 | Login do cliente | **Só CPF** faz login (o produto só tem pessoa física); a função de login lê **UUID, CPF, nome e status** (ampliado pela ADR-018 na CR-006; antes só `UUID`, `CPF` e `IS_ACTIVE`) | ADR-016 (substitui a ADR-015; sobre ADR-012), ADR-018 | `DATA_MODEL.md` §2.3.4; `SECURITY.md` §1 |
| 8 | Perfis e documento | Administrador **herda** mecânico, recepção e almoxarife e corrige **só o CPF** (a baixa manual de estoque fica só com o almoxarife, item 17) | RN-046, RN-034, CR-002, CR-003 | `SECURITY.md` §2; `API_CONTRACTS.md` §4.3 |
| 9 | Emissor do adendo | **Billing**, a pedido do mecânico | RN-020, CR-002 | `API_CONTRACTS.md` §2.5 |
| 10 | Avisos | O **Billing envia, por WhatsApp (Evolution API)** (evento para mensagem), ao cliente e à recepção; **não há e-mail** (a CR-003 corrigiu a CR-002) | RN-028, RN-024, CR-003 | `API_CONTRACTS.md` §6.6 |
| 11 | Momento do pagamento | **Ao finalizar a OS**; o pagamento **libera a entrega** (não "avança" a OS) | RN-022, RN-014, CR-002 | §5.1 passos 4 e 6 |
| 12 | Emissor dos tokens | A **função de login do Mekano-Serverless** emite os tokens de cliente, de equipe e de serviço (deixou de ser "emissor externo" pela CR-006); os serviços só validam | RN-046, RN-062, RN-063, ADR-017 (substitui a ADR-001), CR-002, CR-006 | `SECURITY.md` §1 |
| 13 | Perfil financeiro | **Removido**; a recepção opera o pagamento manual | RN-046, CR-002 | `SECURITY.md` §2 |
| 14 | Status da OS | `GET /os/{id}/status` **exige login** | RN-046, CR-002 | `API_CONTRACTS.md` §1.5; `SECURITY.md` §2.2 |
| 15 | Cliente empresa e CNPJ (A, A2) | **Sem CNPJ**: o produto só trata pessoa física, e a nota fiscal não tem CNPJ do fornecedor | RN-030, RN-034, RN-041, RN-058, CR-003, ADR-016 | `DATA_MODEL.md` §2.3.1, §2.3.2, §2.4.4; `API_CONTRACTS.md` §4, §5.8; `ERROR_CATALOG.md` |
| 16 | Recusa de reserva de peça (B) | A **OS volta a Aguardando aprovação** (evento `ReservaPecasRecusada`, nome proposto, publicado pelo Supplies) | RN-043, CR-003, CR-004 | §5.2; `DATA_MODEL.md` §2.1.1, §2.4.6; `API_CONTRACTS.md` §6.4 (efeito sobre o orçamento e o adendo: itens 23 e 23b) |
| 17 | Baixa manual (C) | **Só o almoxarife**; o administrador não herda | RN-037, RN-046, CR-003 | `SECURITY.md` §2 |
| 18 | Entrega com adendos (D) | Libera **quando tudo estiver pago** (original e todos os adendos aprovados); `entregaLiberada` (nome proposto; mecanismo decidido no item 28) | RN-059, CR-003, CR-004 | §5.1 passo 4; `API_CONTRACTS.md` §1.14, §6.3 |
| 19 | Requisição enviada (E) | `ENVIADA` continua e **conta como pendente** (com `ABERTA`) | RN-044, CR-003 | `DATA_MODEL.md` §2.4.3 |
| 20 | Aviso por WhatsApp (F) | **Só WhatsApp pela Evolution API**; sem e-mail nem provedor de e-mail | RN-028, CR-003 | `API_CONTRACTS.md` §6.6 |
| 21 | Status da OS pelo cliente (G) | Cliente vê **só a própria OS**; a equipe vê **qualquer OS**, **inclusive o almoxarife** (item 27) | RN-046, CR-003, CR-004 | `API_CONTRACTS.md` §1.5; `SECURITY.md` §2.2 |
| 22 | Telefone do aviso | Fica no **cadastro do cliente (Registry), obrigatório**; o Billing o consulta e não o guarda; o **número da recepção é configuração do Billing**; formato decidido no item 26 | RN-061 (`meetings/2026-12-19-07.md`), CR-004 | `DATA_MODEL.md` §2.3.1, §2.2.1; `API_CONTRACTS.md` §4.1, §6.6, §7 |
| 23 | Recusa de reserva: orçamento aprovado | O Billing **cancela o orçamento aprovado e gera um novo** (**refaz**; o prazo de 72 h recomeça). A OS publica `RefazerOrcamentoSolicitado` (nome proposto) ao consumir `ReservaPecasRecusada`, e o Billing o consome | RN-043, CR-004 | §5.2; `DATA_MODEL.md` §2.2.1; `API_CONTRACTS.md` §6.2, §6.3, §6.5 |
| 23b | Recusa vinda de adendo | Com a OS `EM_EXECUCAO`, ela **continua `EM_EXECUCAO`** e **só o adendo volta a pendente de aprovação** | RN-043, CR-004 | §5.1 passo 7, §5.2; `DATA_MODEL.md` §2.1.1, §2.2.1; `API_CONTRACTS.md` §6.2; `ACCEPTANCE_CRITERIA.md` (RN-043) |
| 24 | Execution e a volta da OS | O Execution **tira a OS da fila** quando ela volta a Aguardando aprovação e **a recria na reaprovação** | RN-043, CR-004 | §5.2; `DATA_MODEL.md` §2.5.1 |
| 25 | Falha no envio do WhatsApp | **Não desfaz** o fato de negócio: o Billing **registra o aviso, tenta reenviar e, persistindo a falha, gera alerta** (RN-048). Onde roda a Evolution API: no repositório do Billing (item 47, CR-007) | RN-028, RN-048, CR-004 | §5.5; `DATA_MODEL.md` §2.2.7; `API_CONTRACTS.md` §6.6; `SECURITY.md` §3 e §5 |
| 26 | Formato do telefone | **10 ou 11 dígitos, com DDD e sem DDI**; o sistema **acrescenta 55 ao enviar**; fora do formato, **400**. Vale para o cliente (Registry) e para o número da recepção (configuração do Billing). Telefone do seed `V5`: número fictício a definir nos dados de teste (item 47, CR-007) | RN-061, CR-004 | `DATA_MODEL.md` §2.3.1; `API_CONTRACTS.md` §4.1, §6.6; `ERROR_CATALOG.md` (ERR-017) |
| 27 | Almoxarife e o status da OS | O almoxarife **consulta o status de qualquer OS** | RN-046, CR-004 | `API_CONTRACTS.md` §1.5; `SECURITY.md` §2.2 |
| 28 | `entregaLiberada` | O **Billing informa**, no evento de pagamento confirmado, se a entrega está liberada (campo `entregaLiberada`, nome proposto) e a **OS apenas aplica** | RN-059, CR-004 | §5.1 passo 4; `API_CONTRACTS.md` §1.14, §6.3 |
| 29 | Prazo de 72 h do adendo ao voltar a pendente (P1) | **Recomeça**: `EXPIRA_EM` é recalculado como o instante da volta + 72 h | RN-043, RN-059, CR-005 | §5.1 passo 7, §5.2; `DATA_MODEL.md` §2.2.1; `API_CONTRACTS.md` §2, §6.3; `ACCEPTANCE_CRITERIA.md` (RN-043, RN-059) |
| 30 | Itens do adendo recusado (P2) | O item da OS **guarda o orçamento ou adendo de origem** (`os_itens.ORCAMENTO_ORIGEM_UUID`, nome proposto); a OS **retira os itens de um adendo recusado** por essa referência | RN-020, RN-043, CR-005 | §5.1 passo 7, §5.2; `DATA_MODEL.md` §2.1.2; `API_CONTRACTS.md` §6.2, §6.3 |
| 31 | `ENTROU_EM` da fila recriada (P3) | É o **instante novo da recriação**; a prioridade manual é mantida | RN-013, RN-043, CR-005 | §5.2; `DATA_MODEL.md` §2.5.1 |
| 32 | Reenvio do WhatsApp (P4) | **Até 3 reenvios, após 1, 5 e 15 minutos**; depois, `FALHA_DEFINITIVA` e alerta (RN-048) | RN-028, CR-005 | §5.5; `DATA_MODEL.md` §2.2.7; `API_CONTRACTS.md` §6.6 |
| 33 | Orçamento cancelado e substituído (P5) | **Sem evento próprio** para a OS; a OS não é cancelada, e o único evento é o `OrcamentoGerado` do novo | RN-018, CR-005 | §5.1 passo 3, §5.2; `API_CONTRACTS.md` §6.3; `ACCEPTANCE_CRITERIA.md` (RN-018) |
| 34 | Entrega da OS Cancelada sem liberação (D1) | A OS `CANCELADA` vai a `ENTREGUE` **mesmo com `statusEntrega = NAO_LIBERADA`**, sem 409 (o cliente pode ter recusado o orçamento) | RN-003, CR-005 | `API_CONTRACTS.md` §1.14; `ERROR_CATALOG.md` (ERR-053); `DATA_MODEL.md` §2.1.1 |
| 35 | Estoque mínimo com requisição pendente (D2) | **Não abre outra**: só uma pendente (`ABERTA` ou `ENVIADA`) por peça; índice único parcial proposto | RN-038, CR-005 | §5.6; `DATA_MODEL.md` §2.4.3; `API_CONTRACTS.md` §5.3, §5.5; `ERROR_CATALOG.md` (ERR-069) |
| 36 | OS não encerradas por peça (D3) | **Índice** sobre `os_itens.REFERENCIA_UUID` (decisão técnica da RN-031, sem RN nova); `Aguardando execução` já consta do REQUIREMENTS §4 | RN-031, CR-005 | `DATA_MODEL.md` §2.1.2; `API_CONTRACTS.md` §1.15 |
| 37 | Login por CPF no escopo | A função de login **entra no escopo**; **Mekano-Serverless é o repositório canônico** e `mekano-shared-infra/lambdas/auth` é espelho | RN-062, ADR-017 (substitui a ADR-001), CR-006 | `SECURITY.md` §1; `API_CONTRACTS.md` §10 |
| 38 | Claims do token do cliente | Os que o código emite: Ed25519, `iss` e `aud` `mekano-api`, `sub` = UUID do cliente, `name`, `groups` = `["cliente"]`, `jti`, validade 900 s. **Sem** claim `clienteUuid` e **sem** perfil `CLIENTE` (o perfil é o valor `cliente` em `groups`) | RN-062, ADR-017, CR-006 | `SECURITY.md` §1.1 |
| 39 | Dados lidos pelo login | UUID, CPF, nome e status do cliente, no banco do Registry, com credencial somente leitura; o token leva o nome | ADR-012, ADR-018, RN-062 | `DATA_MODEL.md` §2.3.4; `SECURITY.md` §1 e §3 |
| 40 | Tokens de equipe e de serviço | Emitidos **pela mesma função**, com a mesma chave e o mesmo emissor dos tokens de cliente; a autenticação de equipe e de serviço foi decidida na CR-007 (item 43) | RN-063, RN-046, CR-006, CR-007 | `SECURITY.md` §1.2; `API_CONTRACTS.md` §10 |
| 41 | Infra por serviço | Cada repositório de serviço tem a **sua infraestrutura e o seu banco**; a infra do Execution (DynamoDB, fila, permissões, manifestos) é criada **no repositório do Execution**. O papel do `mekano-shared-infra`, dos repositórios K8s e Database foi decidido na CR-007 (item 44) | RN-050, RN-051, ADR-019 | §6, §7 |
| 42 | Observabilidade dos 5 serviços | A pilha (Prometheus, Grafana, Loki e Alloy) **monitora os 5 serviços**, com painéis, alertas e correlation id; o repositório de observabilidade faz parte do produto | RN-056, CR-006 | §6.1 |
| 43 | Autenticação de equipe e de serviço (PEND-009) | A **equipe entra com usuário e senha cadastrados no Registry** (senha só como hash); cada **serviço entra com identificador e segredo guardados no Secrets Manager**. A função de login valida e emite o token. Rotas e campos propostos: `POST /auth/token/equipe` e `POST /auth/token/servico` | RN-063, CR-007 | `SECURITY.md` §1.2; `API_CONTRACTS.md` §10.2; `DATA_MODEL.md` §2.3.5; `ACCEPTANCE_CRITERIA.md` (RN-063) |
| 44 | Papel do `mekano-shared-infra` e dos repositórios arquivados (PEND-010) | **Só referência e histórico**; cada serviço provisiona toda a sua infraestrutura e o seu banco, inclusive rede e cluster; tasks de infraestrutura em cada serviço; a branch canônica do shared-infra deixa de importar | RN-050, RN-051, ADR-019, CR-007 | §6, §7; `SECURITY.md` §6 |
| 45 | Rota do login e perfis do cliente (PEND-011, PEND-014b) | Rota **`POST /auth/token`**; a função **lê e usa os perfis** do cadastro do cliente para montar `groups`. Coluna de perfis no Registry: proposta, lacuna aberta (item 12) | RN-062, ADR-020, CR-007 | `API_CONTRACTS.md` §10.1; `DATA_MODEL.md` §2.3.4; `SECURITY.md` §1.1 |
| 46 | Prioridade manual e estados na fila (PEND-012) | **9 é a prioridade mais alta**; `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` **ficam fora da fila** | RN-013, CR-007 | §5.1 passo 5; `DATA_MODEL.md` §2.5.1; `API_CONTRACTS.md` §3.7 |
| 47 | Evolution API e telefone do seed (PEND-013) | A Evolution API é **implantada pelo repositório do Billing** (instância `mekano`, chave em segredo, manifestos copiados de `k8s/evolution*.yaml` do repositório K8s arquivado, volume persistente da sessão). O telefone do seed do Registry é **número fictício a definir nos dados de teste** (sugestão proposta: `11999990001`) | RN-028, RN-061, CR-007 | §6.2; `DATA_MODEL.md` §2.3.3; `SECURITY.md` §3 |
| 48 | `POST /internal/estoque/movimentos` (PEND-014a) | **Mantido para uso operacional do almoxarife**, sem chamador entre serviços; **RN-037 prevalece** (baixa manual só do almoxarife; o administrador não herda) | RN-037, RN-010, RN-011, CR-007 | `API_CONTRACTS.md` §5.1; `SECURITY.md` §2.2 |
| 49 | Cobertura de 80% e SonarCloud nos novos repositórios | Valem também para o **Mekano-Serverless** e o **repositório de observabilidade** (leitura de "sim, entram" como os dois repositórios) | RN-052, RN-053, CR-007 | §6; `quality/TEST_STRATEGY.md` |
| 50 | Chave pública do JWT | Como o `mekano-shared-infra` é só referência, a chave pública compartilhada fica em **Secrets Manager provisionado pelo repositório do emissor (Mekano-Serverless)** e lida pelos 5 serviços (**interpretação desta tradução**, derivada da ADR-019) | RN-063, ADR-019 | `SECURITY.md` §1, §3; §7 |
| 51 | Perfil do cliente no token (PEND-014b, ADR-020 ajustada) | O perfil do cliente é **só `cliente`, valor único e não editável**; `groups` é sempre `["cliente"]`. Coluna `PERFIS` (proposta) com CHECK de valor único e **sem API de alteração**; **não há risco de elevação por perfil** | RN-062, CR-008 | `DATA_MODEL.md` §2.3.1, §2.3.4; `SECURITY.md` §1.1, §6; `API_CONTRACTS.md` §4, §10.1 |
| 52 | Cadastro da equipe e primeiro administrador | O **administrador cadastra** os usuários da equipe no Registry (`POST /usuarios-equipe`, rota e campos **propostos**); o **primeiro administrador nasce do seed** (ADR-003); a **função de login lê `usuarios_equipe`** com a mesma credencial somente leitura (**exceção da ADR-012 estendida** como decisão da CR-008) | RN-063, ADR-003, ADR-012, CR-008 | `DATA_MODEL.md` §2.3.5; `API_CONTRACTS.md` §4.11, §10.2; `SECURITY.md` §1.2; `ERROR_CATALOG.md` (ERR-018, ERR-080, ERR-081) |
| 53 | Gate do repositório de observabilidade | Sem cobertura de 80% (só Terraform e configuração): o CI falha se falhar `terraform validate`, a formatação, o lint ou o Sonar | RN-052, RN-053, CR-008 | §6; `quality/TEST_STRATEGY.md` (L-04 resolvida) |
| 54 | Grafana e retenção | Senha do Grafana **em segredo fora do repositório**, **senha exposta trocada**, **acesso restrito**; **retenção de 7 dias** no Prometheus e no Loki | RN-056, CR-008 | §6, §6.1; `SECURITY.md` §3, §5, §6 |
| 55 | Banco da Evolution API | **Schema próprio no banco do Billing** (nome proposto `evolution_api`, usuário dedicado) | RN-028, CR-008 | §6.2; `DATA_MODEL.md` §2.2.8 |
| 56 | Rede e cluster compartilhados | A **rede e o cluster são criados pelo repositório da OS**; os outros 4 serviços fazem o deploy nele, com namespace, banco e pipeline próprios; shared-infra e repositórios arquivados só referência. A ordem de implantação passa a ter a OS primeiro | RN-050, ADR-021 (ajusta a ADR-019), CR-008 | §6, §7; `quality/TRACEABILITY.md` |
| 58 | Descoberta da rede e do cluster | Os outros serviços descobrem a rede e o cluster da OS **por tags e nomes**, sem SSM (VPC `Name=mekano-vpc`; sub-redes por `internal-elb` e `elb`; cluster `mekano-eks`) | RN-050, CR-009 | §7 |
| 59 | Ambiente único | Um único ambiente na AWS, uma VPC e um cluster para todos os serviços; nomes sem sufixo de ambiente | ADR-023, CR-009 | §7 |
| 60 | Endpoint público do EKS | Aberto a 0.0.0.0/0 (o deploy pelo GitHub Actions precisa alcançá-lo), **risco aceito** do projeto acadêmico | ADR-022, CR-009 | `SECURITY.md` §6 |
| 57 | Limite de tentativas de login | **5 tentativas erradas bloqueiam por 15 minutos**, por CPF ou usuário e por origem. Interpretações **propostas**: contadores independentes (qualquer um bloqueia); conta o `401` mesmo para CPF ou usuário inexistentes; resposta `429` com `Retry-After` (ou `401`); contador em DynamoDB da função com CPF e usuário só como HMAC; serviço limitado só por origem | RN-064, CR-008 | `SECURITY.md` §1.4, §6; `API_CONTRACTS.md` §10.4; `ERROR_CATALOG.md` (ERR-079); `DATA_MODEL.md` §2.6 |

### 9.2 Em aberto

1. _(resolvido pela CR-007, PEND-012: **9 é a prioridade mais alta**, §9.1 item 46; número mantido sem renumerar)_
2. _(retirado pela CR-006: os claims do JWT do cliente foram decididos como os que o código emite, §9.1 item 38; número mantido sem renumerar)_
3. _(resolvido pela CR-007, PEND-009: equipe com usuário e senha no Registry e serviço com identificador e segredo no Secrets Manager, §9.1 itens 43 e 50; a validação nos serviços usa a **chave pública JWT compartilhada**; número mantido sem renumerar)_
4. _(retirado pela CR-004: o formato do telefone foi decidido, §9.1 item 26; número mantido sem renumerar)_
5. _(resolvido pela CR-007, PEND-012: `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` **ficam fora da fila**, §9.1 item 46; número mantido sem renumerar)_
6. _(resolvido pela CR-007, PEND-014a: `POST /internal/estoque/movimentos` **mantido para uso operacional do almoxarife**, sem chamador entre serviços, §9.1 item 48; número mantido sem renumerar)_
7. _(resolvido pela CR-007, PEND-013: a Evolution API é implantada pelo repositório do Billing, §6.2 e §9.1 item 47; número mantido sem renumerar)_
8. _(resolvido pela CR-007, PEND-013: telefone do seed `V5` é número fictício a definir nos dados de teste, com sugestão proposta `11999990001`, §9.1 item 47; número mantido sem renumerar)_

9. _(resolvido pela CR-007, PEND-011: a rota do login é **`POST /auth/token`**, §9.1 item 45; número mantido sem renumerar)_
10. _(resolvido pela CR-007, PEND-009: §9.1 item 43; número mantido sem renumerar)_
11. _(resolvido pela CR-007, PEND-010, ADR-019: shared-infra e repositórios arquivados só de referência; a branch canônica deixa de importar, §9.1 item 44; número mantido sem renumerar)_
12. _(resolvido pela CR-008, RN-062: o perfil do cliente é só `cliente`, valor único e não editável, sem API de alteração; o risco de elevação por perfil deixa de existir, §9.1 item 51; número mantido sem renumerar)_
13. _(resolvido pela CR-008, RN-052: no repositório de observabilidade o gate é `terraform validate`, formatação, lint e Sonar, sem cobertura de 80%, §9.1 item 53; número mantido sem renumerar)_
14. _(resolvido em parte pela CR-008, RN-063: o administrador cadastra, o primeiro administrador nasce do seed e a leitura de `usuarios_equipe` pela função de login estende a exceção da ADR-012, §9.1 item 52; troca e recuperação de senha, edição e inativação seguem sem definição, §9.3; número mantido sem renumerar)_
15. _(resolvido pela CR-008, RN-056: senha em segredo, senha exposta trocada, acesso restrito e retenção de 7 dias, §9.1 item 54; número mantido sem renumerar)_
16. _(resolvido pela CR-008, RN-050 e ADR-021: rede e cluster compartilhados, criados pelo repositório da OS, §9.1 item 56; número mantido sem renumerar)_
17. **RN-064, interpretações do limite de tentativas (novo, CR-008):** a RN diz "mesmo CPF ou usuário, ou a mesma origem", sem definir contadores separados ou em conjunto (a meeting deixou a escolha para a tradução), a resposta no bloqueio, o login de serviço, o que conta como tentativa errada, nem onde guardar o contador. **Propostos** em `API_CONTRACTS.md` §10.4 e `DATA_MODEL.md` §2.6 (contadores independentes; `429`; DynamoDB próprio da função; serviço só por origem). Riscos: origem atrás de NAT bloqueia vários usuários; terceiro pode bloquear o CPF de um cliente. Pendente de confirmação do operador.
18. **RN-063, manutenção dos usuários da equipe (novo, CR-008):** o administrador cadastra e o primeiro nasce do seed, mas **troca e recuperação de senha, edição, inativação e listagem** de usuários da equipe não foram decididas. Pendente de decisão.
19. **ADR-021, dependência de rede e cluster da função de login e da observabilidade (novo, CR-008):** a ADR-021 fala dos 4 outros serviços. A **função de login** precisa alcançar o RDS do Registry e a **pilha de observabilidade** coleta métricas e logs do cluster; se ambas dependem da rede e do cluster criados pela OS, isso amplia o acoplamento de ordem (interpretação: sim). Pendente de confirmação.

### 9.3 Dúvidas novas

**CR-008 (20/12/2026):** os itens 12 a 16 foram resolvidos; as dúvidas novas são o limite de tentativas (§9.2 item 17), a manutenção dos usuários da equipe (item 18) e a dependência da função de login e da observabilidade em relação à rede e ao cluster da OS (item 19).

As 6 dúvidas abertas pela CR-003 foram respondidas pelo operador (CR-004, `meetings/2026-12-19-08.md`) e estão na §9.1, itens 23 a 28. **Novas desta atualização (CR-007):** o que medir de cobertura no repositório de observabilidade (§9.2 item 13), o cadastro e a manutenção dos usuários da equipe e a leitura da tabela pela função de login (item 14) e a rede e o cluster por serviço (item 16); a lacuna dos perfis no cadastro do cliente segue como item 12.

## 10. Artefatos não aplicáveis

**UI_SPEC.md não se aplica.** O produto não tem front-end (ADR-006; REQUIREMENTS §1 "Out of scope"; charter §4). Fila e histórico de execução são consumidos por API e Swagger. Não foram gerados `UI_SPEC.md`, `DESIGN_BRIEF.md` nem prompts de Figma. Se um front-end entrar no escopo, um novo ADR substitui o ADR-006 e a tradução da UI deve ser rodada.

## 11. Cobertura das RNs em arquitetura

| RN | Destino |
|---|---|
| RN-004, RN-007, RN-008, RN-009, RN-010, RN-011, RN-014, RN-036 | §5.1, §5.2, §5.3, §5.4 |
| RN-015 | §5.1, `SECURITY.md` §4 |
| RN-013, RN-020, RN-022, RN-024, RN-034, RN-044, RN-046, RN-059 (detalhadas pela CR-002) | §5.1, §9.1 (CR-005: decisões 29 a 31) |
| RN-029, RN-049 | §3, §4, §5.2 |
| RN-047, RN-048 | §3, §5.4 |
| RN-050 a RN-056 | §6, §7 (RN-050: rede e cluster da OS compartilhados, ADR-021, §9.1 decisão 56; RN-052: gate do repositório de observabilidade, decisão 53) |
| RN-051 | §1, §4 |
| RN-028, RN-061 | §5.1 passo 2, §5.5, §9.1 (decisões 10, 20, 22, 25, 26 e 32) |
| RN-043, RN-059 | §5.1 passos 3, 4 e 7, §5.2, §9.1 (decisões 16, 18, 23, 23b, 24, 28, 29, 30 e 31) |
| RN-003, RN-018, RN-031, RN-038 (CR-005) | §5.1 passo 3, §5.2, §5.6, §7, §8, §9.1 (decisões 33 a 36) |
| RN-046, RN-062, RN-063 | `SECURITY.md` §1, §9.1 (decisões 27, 37 a 40, 43, 45, 50, 51 e 52), §9.2 (itens 12 e 14, resolvidos pela CR-008), §8 |
| RN-064 (CR-008) | `SECURITY.md` §1.4 e §6; §9.1 (decisão 57), §9.2 (item 17) |
| RN-028 (CR-008) | §6.2, §7, §9.1 (decisão 55) |
| RN-056 (CR-006, CR-008) | §1, §6, §6.1, §9.1 (decisões 42 e 54) |
| RN-050, RN-051 (resposta 7, PEND-010, ADR-019, CR-007) | §6, §7, §8, §9.1 (decisões 41 e 44), §9.2 (itens 11 e 16) |
| RN-013 (PEND-012, CR-007) | §4, §5.1 passo 5, §8, §9.1 (decisões 4b e 46) |
| RN-028, RN-061 (PEND-013, CR-007) | §6.2, §7, §8, §9.1 (decisão 47) |
| RN-010, RN-011, RN-037 (PEND-014a, CR-007) | §8, §9.1 (decisão 48) |
| RN-052, RN-053 (CR-007) | §1, §6, §7, §9.1 (decisão 49), §9.2 (item 13) |
| RN-001, RN-002, RN-003, RN-005, RN-006, RN-012, RN-013, RN-016 a RN-027, RN-030 a RN-035, RN-037 a RN-045, RN-057 a RN-061 | §4, §5.1 (detalhe em `API_CONTRACTS.md` e `DATA_MODEL.md`) |
