# Data Model — Mekano

> **Derived from:** REQUIREMENTS.md (RN-001 a RN-064, CR-001, CR-002, CR-003, CR-004, CR-005, CR-006, CR-007, CR-008), DECISIONS.md (ADR-005, ADR-007, ADR-009, ADR-012, ADR-016, ADR-017, ADR-018, ADR-019, ADR-020, ADR-021; a ADR-015 foi substituída pela ADR-016; a ADR-018 é ajustada pela ADR-020, cujo ponto dos perfis a RN-062 (CR-008) volta a fixar em `cliente`; a ADR-019 é ajustada pela ADR-021), `reverse/<BC>/REVERSE_REPORT_*` §2 e `reverse/DIVERGENCIAS_CONSOLIDADO.md`.
> **Last updated:** 20/12/2026 (CR-008)

O Mekano é **um produto único** com 5 microsserviços (OS, Billing, Execution, Registry, Supplies). O monólito `Mekano-API` é o legado substituído e **não tem modelo aqui**, pois ADR-005 proíbe migração de dados. Cada serviço tem banco próprio e nenhum acessa o banco de outro (RN-051). A única exceção consciente é a função de login por CPF (Mekano-Serverless, no escopo, ADR-017), que lê `clientes` do Registry com credencial somente leitura, limitada às colunas UUID, CPF, nome, status e perfil (ADR-012, ADR-016, ADR-018; §2.3.4) e, no login da equipe, às colunas de login da tabela `usuarios_equipe` (RN-063; §2.3.5). **Decidido na CR-008:** a exceção da ADR-012 **se estende a `usuarios_equipe`**, com a **mesma credencial somente leitura**. As **tentativas de login** (RN-064) não ficam no banco do Registry, porque a credencial dele não escreve: o alvo **proposto** é uma tabela própria da função, em DynamoDB (§2.6).

## 0. Convenções

- **Alvo, não retrato do código:** a coluna **Estado** marca `existente` (já no HEAD congelado), `alterado` ou `novo`. Divergências do código atual citam `reverse/DIVERGENCIAS_CONSOLIDADO.md` (D-NN, C-NN).
- **Colunas em MAIÚSCULAS** (regra do kit). No PostgreSQL, sem aspas, `CLIENTE_UUID` e `cliente_uuid` são o mesmo identificador; as migrations Flyway atuais usam minúsculas. Tabelas mantêm o nome físico real.
- **Tipos:** PostgreSQL 16 em OS, Billing, Registry e Supplies; DynamoDB no Execution (ADR-009, RN-051). Tamanhos de `VARCHAR` não citados vêm das migrations `V*__*.sql`.
- **Datas** em UTC (REQUIREMENTS §10); `*_EM`, `CREATED_AT`, `UPDATED_AT` são `TIMESTAMP`.
- **Chaves:** `ID BIGINT` identity (interna) + `UUID` único (pública e referência lógica entre serviços; **nunca FK entre bancos**).
- **Auditoria padrão** (`CREATED_AT`, `UPDATED_AT`, `CREATED_BY`, `UPDATED_BY`, `DELETED_AT`, `IS_ACTIVE`) existe em OS, Registry e Supplies. O `CONSTITUTION.md` do container é um stub sem convenção de banco.
- **Dados fictícios** (ADR-007): sem classificação LGPD; o CPF é identificador sensível só para controle de acesso (`SECURITY.md`).
- As respostas do operador às perguntas da primeira tradução estão em `ARCHITECTURE.md` §9.1 (CR-002, CR-003, CR-004, CR-005 e ADR-016). Itens marcados **proposto** são escolha desta tradução, não decisão do operador.

---

## 1. Diagramas ER (por serviço)

### 1.1 OS-Service

```mermaid
erDiagram
    ordens_de_servico {
        BIGINT ID PK
        UUID UUID
        UUID CLIENTE_UUID "ref. logica Registry"
        UUID VEICULO_UUID "ref. logica Registry"
        VARCHAR STATUS
        VARCHAR STATUS_ENTREGA
        UUID ORCAMENTO_UUID "ref. logica Billing"
        BIGINT VERSION
        TIMESTAMP CREATED_AT
        TIMESTAMP UPDATED_AT
        UUID CREATED_BY
        UUID UPDATED_BY
        TIMESTAMP DELETED_AT
        BOOLEAN IS_ACTIVE
    }
    os_itens {
        BIGINT ID PK
        BIGINT OS_ID FK
        VARCHAR TIPO
        UUID REFERENCIA_UUID "ref. logica Registry"
        UUID ORCAMENTO_ORIGEM_UUID "ref. logica Billing, CR-005"
        NUMERIC VALOR_UNITARIO
        BIGINT QUANTIDADE
    }
    os_status_historico {
        BIGINT ID PK
        UUID OS_UUID FK
        VARCHAR STATUS_ANTERIOR
        VARCHAR STATUS_NOVO
        VARCHAR USUARIO_ID
        VARCHAR PERFIL
        TIMESTAMP OCORRIDO_EM
    }
    outbox_events {
        BIGINT ID PK
        UUID EVENT_ID
        VARCHAR STATUS
    }
    processed_events {
        BIGINT ID PK
        UUID EVENTO_ID
    }
    ordens_de_servico ||--o{ os_itens : "OS_ID cascade"
    ordens_de_servico ||--o{ os_status_historico : "OS_UUID"
```

### 1.2 Billing-Service

```mermaid
erDiagram
    orcamentos {
        BIGINT ID PK
        UUID UUID
        UUID ORDEM_SERVICO_UUID "ref. logica OS"
        UUID CLIENTE_UUID "ref. logica Registry (consulta o telefone)"
        VARCHAR TIPO "INICIAL ou ADENDO"
        UUID ORCAMENTO_ORIGEM_UUID FK
        UUID SUBSTITUIDO_POR_UUID FK "proposto, CR-004"
        NUMERIC VALOR_TOTAL
        VARCHAR STATUS
        TIMESTAMP CRIADO_EM
        TIMESTAMP EXPIRA_EM
    }
    itens_orcamento {
        BIGINT ID PK
        BIGINT ORCAMENTO_ID FK
        BIGINT QUANTIDADE
        NUMERIC VALOR_UNITARIO
    }
    pagamentos {
        BIGINT ID PK
        UUID UUID
        UUID ORCAMENTO_UUID FK
        NUMERIC VALOR
        VARCHAR STATUS
        TIMESTAMP CRIADO_EM
    }
    pedidos_pagamento {
        BIGINT ID PK
        UUID UUID
        UUID ORCAMENTO_UUID FK
        NUMERIC VALOR
        VARCHAR STATUS
        BIGINT VERSAO
        TIMESTAMP CRIADO_EM
        TIMESTAMP ATUALIZADO_EM
    }
    outbox_events {
        BIGINT ID PK
        UUID EVENT_ID
        VARCHAR STATUS
    }
    processed_events {
        BIGINT ID PK
        UUID EVENTO_ID
    }
    avisos_whatsapp {
        BIGINT ID PK
        UUID UUID
        UUID EVENT_ID "evento de origem"
        UUID ORDEM_SERVICO_UUID "ref. logica OS"
        UUID CLIENTE_UUID "ref. logica Registry"
        VARCHAR DESTINATARIO "CLIENTE ou RECEPCAO"
        VARCHAR STATUS
        INT TENTATIVAS
        TIMESTAMP PROXIMA_TENTATIVA_EM
    }
    orcamentos ||--o{ itens_orcamento : "ORCAMENTO_ID cascade"
    orcamentos ||--o| pagamentos : "ORCAMENTO_UUID unico"
    orcamentos ||--o{ pedidos_pagamento : "ORCAMENTO_UUID"
    orcamentos |o--o{ orcamentos : "ORCAMENTO_ORIGEM_UUID adendo"
```

### 1.3 Registry-Service

```mermaid
erDiagram
    clientes {
        BIGINT ID PK
        UUID UUID
        VARCHAR CPF
        VARCHAR TELEFONE "obrigatorio, 10 ou 11 digitos (RN-061)"
        VARCHAR PERFIS "so cliente, CHECK de valor unico (RN-062)"
        BOOLEAN IS_ACTIVE
        TIMESTAMP CREATED_AT
        TIMESTAMP UPDATED_AT
        VARCHAR CREATED_BY
        VARCHAR UPDATED_BY
        TIMESTAMP DELETED_AT
    }
    veiculos {
        BIGINT ID PK
        UUID UUID
        UUID CLIENTE_UUID FK
        VARCHAR PLACA
        BOOLEAN IS_ACTIVE
    }
    pecas {
        BIGINT ID PK
        UUID UUID
        VARCHAR CODIGO
        NUMERIC VALOR_UNITARIO
        BOOLEAN IS_ACTIVE
    }
    servicos {
        BIGINT ID PK
        UUID UUID
        VARCHAR NOME
        NUMERIC VALOR_UNITARIO
        BOOLEAN IS_ACTIVE
    }
    clientes_correcoes_documento {
        BIGINT ID PK
        UUID CLIENTE_UUID FK
        VARCHAR VALOR_ANTERIOR
        VARCHAR VALOR_NOVO
        VARCHAR CORRIGIDO_POR
        TIMESTAMP CORRIGIDO_EM
    }
    usuarios_equipe {
        BIGINT ID PK
        UUID UUID
        VARCHAR USUARIO "proposto, unico"
        VARCHAR SENHA_HASH "so hash (RN-063)"
        VARCHAR PERFIL "equipe, CHECK (RN-063)"
        BOOLEAN IS_ACTIVE
    }
    clientes ||--o{ veiculos : "CLIENTE_UUID"
    clientes ||--o{ clientes_correcoes_documento : "CLIENTE_UUID"
```

`veiculos`, `pecas` e `servicos` carregam as mesmas colunas de auditoria de `clientes` (omitidas do diagrama; ver §2.3).

### 1.4 Supplies-Service

```mermaid
erDiagram
    estoque {
        BIGINT ID PK
        UUID UUID
        UUID PECA_UUID "ref. logica Registry"
        BIGINT SALDO_ATUAL
        BIGINT SALDO_RESERVADO
        BIGINT ESTOQUE_MINIMO
        BIGINT VERSION
        TIMESTAMP CREATED_AT
        TIMESTAMP UPDATED_AT
        VARCHAR CREATED_BY
        VARCHAR UPDATED_BY
    }
    movimentos_estoque {
        BIGINT ID PK
        UUID PECA_UUID
        VARCHAR TIPO
        VARCHAR ORIGEM
        VARCHAR IDEMPOTENCY_KEY
    }
    requisicoes_compra {
        BIGINT ID PK
        UUID UUID
        VARCHAR STATUS
        VARCHAR MOTIVO
        UUID OS_UUID "ref. logica OS"
        UUID PECA_UUID "so ESTOQUE_MINIMO, proposto CR-005"
        VARCHAR APROVADO_POR
        TIMESTAMP CREATED_AT
        TIMESTAMP UPDATED_AT
    }
    itens_requisicao_compra {
        BIGINT ID PK
        UUID REQUISICAO_UUID FK
        UUID PECA_UUID
        BIGINT QUANTIDADE
    }
    nf_entradas {
        BIGINT ID PK
        UUID UUID
        UUID REQUISICAO_UUID FK
        CHAR CHAVE_ACESSO
        VARCHAR FORNECEDOR_NOME
        NUMERIC VALOR_TOTAL
        VARCHAR STATUS
    }
    processed_events {
        BIGINT ID PK
        UUID EVENTO_ID
    }
    estoque ||--o{ movimentos_estoque : "PECA_UUID logico"
    requisicoes_compra ||--o{ itens_requisicao_compra : "REQUISICAO_UUID"
    requisicoes_compra ||--o{ nf_entradas : "REQUISICAO_UUID"
```

### 1.5 Execution-Service (DynamoDB: modelo por chaves, sem FK)

```mermaid
erDiagram
    execucoes {
        STRING OS_UUID PK
        STRING STATUS
        STRING FILA_STATUS "so enquanto na fila"
        STRING FILA_ORDEM "ENTROU_EM e OS_UUID"
        STRING MECANICO_UUID
        NUMBER VERSION
    }
    execucao_eventos {
        STRING OS_UUID PK
        STRING OCORRIDO_EM_SEQ SK
        STRING TIPO_EVENTO
        STRING ORIGEM
    }
    outbox_events {
        STRING EVENT_ID PK
        STRING STATUS
        STRING CREATED_AT
    }
    processed_events {
        STRING EVENTO_ID PK
    }
    execucoes ||--o{ execucao_eventos : "OS_UUID mesma particao logica"
```

### 1.6 Mekano-Serverless (função de login; DynamoDB, proposto)

```mermaid
erDiagram
    login_tentativas {
        STRING CHAVE PK "tipo e hash: CPF, USUARIO ou ORIGEM (RN-064)"
        NUMBER TENTATIVAS "erradas seguidas"
        STRING BLOQUEADO_ATE "UTC, nulo se livre"
        NUMBER TTL "expira o registro"
    }
```

---

## 2. Tabelas

### 2.1 OS-Service (PostgreSQL 16, Flyway; Hibernate em `validate`)

Fonte: `reverse/OS-Service/REVERSE_REPORT_2026-12-17-2145.md` §2 @b368afb. Dono do ciclo de vida da OS; guarda **apenas identificadores** de cliente, veículo, peça, serviço e orçamento.

#### 2.1.1 `ordens_de_servico` (existente / alterado)

| Coluna | Tipo | Obrig. | PK/FK | Descrição | Estado |
|---|---|---|---|---|---|
| ID | BIGINT identity | Sim | PK | Chave interna | existente |
| UUID | UUID | Sim | UNIQUE | Chave pública | existente |
| CLIENTE_UUID | UUID | Sim | ref. lógica Registry | Cliente da OS | existente |
| VEICULO_UUID | UUID | Sim | ref. lógica Registry | Deve pertencer ao cliente (RN-005) | existente |
| STATUS | VARCHAR(30) | Sim | — | Valores em `API_CONTRACTS.md` (StatusOS), **incluindo `AGUARDANDO_EXECUCAO`** (orçamento aprovado, antes de iniciar a execução; faz parte do ciclo, RN-013, CR-002). Alvo: aceita `EM_EXECUCAO` para `CANCELADA` (RN-001) e `CANCELADA` para `ENTREGUE` (RN-003), **inclusive com `STATUS_ENTREGA = NAO_LIBERADA`** (CR-005: o cliente pode ter recusado o orçamento e o veículo deve ser devolvido a ele; a Cancelada não exige liberação de pagamento); `FINALIZADA` nunca vai a `CANCELADA` (RN-002). O código atual proíbe os dois primeiros (D-01, D-02). **Nova transição (RN-043, CR-003):** `AGUARDANDO_EXECUCAO` para `AGUARDANDO_APROVACAO` quando o Supplies recusa a reserva (peça inexistente ou inativa no Registry), registrada em `os_status_historico` com perfil `SISTEMA` (evento `ReservaPecasRecusada`, nome proposto). **Efeitos da recusa (CR-004):** no orçamento inicial, a OS publica `RefazerOrcamentoSolicitado` (nome proposto) e passa a apontar para o novo orçamento ao consumir o `OrcamentoGerado` que o Billing publica; **na recusa vinda de adendo com a OS `EM_EXECUCAO`, `STATUS` não muda** (continua `EM_EXECUCAO`, sem linha em `os_status_historico`) e só o adendo volta a pendente no Billing (os itens do adendo saem do escopo até a reaprovação; **decidido na CR-005:** a OS os retira pela coluna `os_itens.ORCAMENTO_ORIGEM_UUID`, §2.1.2). Sem CHECK hoje; alvo: CHECK com a lista | alterado |
| STATUS_ENTREGA | VARCHAR(30) | Sim | — | `NAO_LIBERADA` (padrão), `LIBERADA_PARA_ENTREGA`, `ENTREGUE`. `NAO_LIBERADA` é o estado "aguardando pagamento" da RN-024 (**sem status novo na OS**, CR-002); o pagamento aprovado leva a `LIBERADA_PARA_ENTREGA` (RN-022). Volta a `NAO_LIBERADA` se o pagamento for estornado antes da entrega (RN-026). **Na OS `CANCELADA` o valor `NAO_LIBERADA` não impede a entrega** (RN-003, CR-005): a regra de entrega liberada só vale para as demais OS. **Só vira `LIBERADA_PARA_ENTREGA` quando o orçamento original e todos os adendos aprovados estão pagos (RN-059, CR-003)**; o cálculo é do Billing, que o **informa** no evento de pagamento (`entregaLiberada`, nome proposto; mecanismo decidido na CR-004), e a OS **apenas aplica** o valor, **sem coluna nova** | existente |
| DESCRICAO_PROBLEMA | VARCHAR(500) | Sim | — | Texto livre, não vazio | existente |
| MOTIVO_CANCELAMENTO | VARCHAR(500) | Não | — | Motivo informado ou vindo de OrcamentoReprovado/Expirado | existente |
| ORCAMENTO_UUID | UUID | Não | ref. lógica Billing | Orçamento vigente; ligado ao consumir `OrcamentoGerado` (RN-012). Na recusa de reserva (RN-043, CR-004) passa a apontar para o **novo** orçamento gerado pelo Billing | existente |
| DATA_APROVACAO | TIMESTAMP | Não | — | Aprovação do orçamento | existente |
| MECANICO_UUID | UUID | Não | — | Mecânico (identificador opaco) | existente |
| EXECUCAO_INICIADA_EM, EXECUCAO_FINALIZADA_EM | TIMESTAMP | Não | — | Base do tempo médio de execução, que **inclui o tempo pausado** (RN-057); a pausa não gera coluna nem evento na OS | existente |
| OBSERVACAO_EXECUCAO | VARCHAR(1000) | Não | — | — | existente |
| ENTREGUE_EM | TIMESTAMP | Não | — | Entrega do veículo | existente |
| RECEBIDO_POR | VARCHAR(200) | Não | — | Quem retirou o veículo | existente |
| VERSION | BIGINT | Sim | — | Bloqueio otimista (padrão 0) | existente |
| CREATED_AT, UPDATED_AT, CREATED_BY, UPDATED_BY, DELETED_AT, IS_ACTIVE | — | — | — | Auditoria e exclusão lógica (`CREATED_BY`/`UPDATED_BY` UUID) | existente |

**Índices:** `idx_os_status_active (STATUS, IS_ACTIVE)`, `idx_os_cliente (CLIENTE_UUID)`, `idx_os_veiculo (VEICULO_UUID)`. Alvo: `(CLIENTE_UUID, STATUS)` para a consulta de existência de OS não encerrada feita pelo Registry (RN-031) e `(STATUS, CREATED_AT)` para a ordenação da RN-013. Para a consulta de OS não encerradas por **peça ou serviço** (RN-031, decisão técnica da CR-005, sem RN nova), ver o índice de `os_itens` (§2.1.2), que se combina com `idx_os_status_active` na junção.

#### 2.1.2 `os_itens` (existente / alterado)

| Coluna | Tipo | Obrig. | PK/FK | Descrição | Estado |
|---|---|---|---|---|---|
| ID | BIGINT identity | Sim | PK | — | existente |
| OS_ID | BIGINT | Sim | FK para ordens_de_servico(ID), ON DELETE CASCADE | — | existente |
| TIPO | VARCHAR | Sim | — | `PECA` ou `SERVICO` | existente |
| REFERENCIA_UUID | UUID | Sim | ref. lógica Registry | Peça ou serviço, sem FK | existente |
| ORCAMENTO_ORIGEM_UUID | UUID | Não | ref. lógica Billing | **Novo (CR-005, RN-020, RN-043):** orçamento inicial ou adendo de onde o item veio. A OS usa essa referência para **retirar do escopo os itens de um adendo recusado** (RN-020) ou que voltou a pendente por recusa de reserva (RN-043) e para devolvê-los na reaprovação. Preenchido em todo item novo (ao consumir `OrcamentoGerado`/`OrcamentoAprovado`); nulo nos itens anteriores à coluna. Nome **proposto** (o mesmo da coluna homônima de `orcamentos`); sem FK (RN-051) | novo |
| DESCRICAO | VARCHAR(255) | Sim | — | Snapshot do catálogo | existente |
| VALOR_UNITARIO | NUMERIC(15,2) | Sim | — | Snapshot na inclusão (D-06). **Alvo:** `CHECK (VALOR_UNITARIO > 0)` (RN-021); hoje sem CHECK | alterado |
| QUANTIDADE | BIGINT | Sim | — | **Alvo:** `CHECK (QUANTIDADE > 0)` (hoje só `@Positive` na API) | alterado |

**Índices (alvo, CR-005):** `idx_os_itens_referencia (REFERENCIA_UUID)` (**decisão técnica da RN-031**, sem RN nova: serve à consulta de OS não encerradas que usam uma peça ou serviço, junto com `ordens_de_servico` por `OS_ID` e `STATUS`; o status mora na outra tabela e por isso **não entra** no índice, que é simples e se combina com `idx_os_status_active` na junção); `idx_os_itens_orcamento_origem (ORCAMENTO_ORIGEM_UUID)` (retirar ou devolver os itens de um adendo, RN-020, RN-043); `(OS_ID)` da FK, se ainda não existir.

#### 2.1.3 `os_status_historico` (novo, RN-006)

REQUIREMENTS §9 deixa "A definir" a tabela de auditoria de status; esta é a proposta de tradução. Substitui a consulta de auditoria do legado (D-28). Escrita na mesma transação da mudança de status.

| Coluna | Tipo | Obrig. | PK/FK | Descrição |
|---|---|---|---|---|
| ID | BIGINT identity | Sim | PK | — |
| OS_UUID | UUID | Sim | FK para ordens_de_servico(UUID) | OS alterada |
| STATUS_ANTERIOR | VARCHAR(30) | Não | — | Nulo na criação; também serve à compensação da RN-014 (voltar ao status anterior) |
| STATUS_NOVO | VARCHAR(30) | Sim | — | — |
| USUARIO_ID | VARCHAR(100) | Sim | — | Usuário (claim do JWT); `SISTEMA` quando a transição vem de evento |
| PERFIL | VARCHAR(30) | Sim | — | `RECEPCIONISTA`, `MECANICO`, `ALMOXARIFE`, `ADMINISTRADOR`, `CLIENTE`, `SISTEMA` (perfis do §2 do REQUIREMENTS) |
| OCORRIDO_EM | TIMESTAMP | Sim | — | UTC |
| EVENT_ID | UUID | Não | — | Evento que causou a transição, se houver |
| OBSERVACAO | VARCHAR(255) | Não | — | — |

**Índice:** `(OS_UUID, OCORRIDO_EM)`. Somente inserção.

#### 2.1.4 `outbox_events` e `processed_events` (existentes)

`outbox_events`: `EVENT_ID` UNIQUE, `AGGREGATE_ID`, `EVENT_TYPE`, `PAYLOAD` TEXT, `STATUS` (`PENDING`, `PUBLISHED`, `FAILED`), `ATTEMPTS`, `LAST_ERROR`, `PUBLISHED_AT`, `CREATED_AT`; índice `idx_outbox_status_created (STATUS, CREATED_AT)`. Relay a cada 5 s, 10 tentativas até `FAILED` (RN-048 exige alerta; `ARCHITECTURE.md` §6).
`processed_events`: `EVENTO_ID` UUID UNIQUE, `TIPO_EVENTO`, `PROCESSADO_EM`. **Alvo:** gravado **na mesma transação** da mudança de negócio, e `ExecucaoFinalizada` deixa de ser descartado e "marcado como processado" (RN-007, RN-008; D-05, C-08).

**Decisão de armazenamento (OS):** a OS não guarda orçamento, pagamento nem estoque (D-06, D-10); o pagamento aparece só como `STATUS_ENTREGA`. Nenhum dado do monólito é migrado (ADR-005).

---

### 2.2 Billing-Service (PostgreSQL 16, Flyway V1 a V5)

Fonte: `reverse/Billing/REVERSE_REPORT_2026-12-17-2330.md` §2 @0e34086. Dono de orçamento, adendo, pagamento e pedido de pagamento (Mercado Pago).

#### 2.2.1 `orcamentos` (existente / alterado)

| Coluna | Tipo | Obrig. | PK/FK | Descrição | Estado |
|---|---|---|---|---|---|
| ID, UUID | BIGINT identity, UUID | Sim | PK, UNIQUE | — | existente |
| ORDEM_SERVICO_UUID | UUID | Não (hoje) | ref. lógica OS | Alvo: sempre preenchido quando nasce de `DiagnosticoFinalizado` (RN-016); criação manual só vale para OS existente (RN-018) | alterado |
| CLIENTE_UUID | UUID | Não | ref. lógica Registry | Vem em `DiagnosticoFinalizado` (proposto); serve para o Billing consultar o **telefone** do cliente no Registry (REST) e enviar o aviso por WhatsApp da RN-028 (RN-061). **O Billing não guarda o telefone**; o número da recepção é **configuração do Billing**, não coluna | novo |
| DESCRICAO | VARCHAR(255) | Sim | — | — | existente |
| VALOR_TOTAL | NUMERIC(19,2) | Sim | — | `CHECK (VALOR_TOTAL >= 0)`; soma dos itens | existente |
| STATUS | VARCHAR | Sim | — | `PENDENTE`, `APROVADO`, `REPROVADO`, `EXPIRADO` (CHECK). `EXPIRADO` hoje é inalcançável (D-07); alvo: expira após 72 h sem aprovação (RN-017). **Novo valor `CANCELADO` (proposto, CR-004):** o orçamento inicial aprovado que o Billing cancela e substitui por outro quando o Supplies recusa a reserva (RN-043); não é reprovação nem expiração e **não gera evento que cancele a OS**. Aprovar ou reprovar um orçamento `CANCELADO` é 409 | alterado |
| CRIADO_EM, EXPIRA_EM | TIMESTAMP | Sim | — | `EXPIRA_EM` = `CRIADO_EM` + 72 h (RN-017). No adendo, `CRIADO_EM` é a **emissão do adendo**, logo o prazo conta da emissão (RN-059, CR-002). **O prazo recomeça** quando o adendo volta a `PENDENTE` por recusa de reserva: `EXPIRA_EM` é recalculado como o instante da volta + 72 h (RN-043, RN-059, CR-005); `CRIADO_EM` não muda | existente |
| TIPO | VARCHAR(10) | Sim | — | `INICIAL` (padrão) ou `ADENDO` (RN-020). O adendo é **emitido pelo Billing a pedido do mecânico** e traz **só os itens novos**; seu `VALOR_TOTAL` é a soma desses itens e é o valor cobrado (RN-059) | novo |
| ORCAMENTO_ORIGEM_UUID | UUID | Não | FK para orcamentos(UUID) | Orçamento aprovado que o adendo complementa; nulo no inicial | novo |
| SUBSTITUIDO_POR_UUID | UUID | Não | FK para orcamentos(UUID) | **Proposto (CR-004, RN-043):** preenchido no orçamento `CANCELADO` com o UUID do novo orçamento que o substituiu (mesmos itens, `PENDENTE`, `CRIADO_EM` = instante da geração e `EXPIRA_EM` = `CRIADO_EM` + 72 h, ou seja, o prazo **recomeça**). Nulo nos demais | novo |
| MOTIVO_REPROVACAO | VARCHAR(255) | Não | — | Opcional (RN-019); segue no evento para a OS | novo |

**Check constraints:** `STATUS IN ('PENDENTE','APROVADO','REPROVADO','EXPIRADO','CANCELADO')`; `VALOR_TOTAL >= 0`; coerência OS x prazo (existente); `TIPO IN ('INICIAL','ADENDO')`; `(TIPO = 'ADENDO') = (ORCAMENTO_ORIGEM_UUID IS NOT NULL)`; `(STATUS = 'CANCELADO') = (SUBSTITUIDO_POR_UUID IS NOT NULL)` (proposto, só `TIPO = 'INICIAL'`).

**Recusa de reserva (RN-043, CR-004), efeitos no Billing:** (a) *orçamento inicial:* ao consumir `RefazerOrcamentoSolicitado` (nome proposto), na mesma transação o Billing marca o orçamento aprovado como `CANCELADO`, cria o novo orçamento `PENDENTE` com os mesmos itens e `SUBSTITUIDO_POR_UUID` apontando para ele, e grava `OrcamentoGerado` no outbox; (b) *adendo:* o adendo volta de `APROVADO` a `PENDENTE` (**sem novo registro**), e o pagamento dele ainda não pago passa a `CANCELADO`; **o prazo de 72 h do adendo recomeça** na volta (decidido na CR-005, RN-043 e RN-059): `EXPIRA_EM` é recalculado como o instante da volta + 72 h, na mesma transação que o devolve a `PENDENTE`, e o job de expiração passa a contar desse novo valor. O orçamento original e os pagamentos já feitos não mudam.
**Índices:** `UNIQUE (UUID)`; **novo** índice único parcial `ux_orcamentos_os_vigente (ORDEM_SERVICO_UUID) WHERE TIPO = 'INICIAL' AND STATUS IN ('PENDENTE','APROVADO')` (RN-018: um orçamento vigente por OS; novo só após reprovação, expiração ou cancelamento por recusa de reserva, pois `CANCELADO` fica fora do índice); `(STATUS, EXPIRA_EM)` para o job de expiração.

#### 2.2.2 `itens_orcamento` (existente / alterado)

| Coluna | Tipo | Obrig. | PK/FK | Descrição | Estado |
|---|---|---|---|---|---|
| ID | BIGINT identity | Sim | PK | — | existente |
| ORCAMENTO_ID | BIGINT | Sim | FK para orcamentos(ID), ON DELETE CASCADE | — | existente |
| DESCRICAO | VARCHAR(255) | Sim | — | Snapshot livre | existente |
| QUANTIDADE | BIGINT | Sim | — | `CHECK (> 0)` | existente |
| VALOR_UNITARIO | NUMERIC(19,2) | Sim | — | Hoje `CHECK (>= 0)`. **Alvo:** `CHECK (VALOR_UNITARIO > 0)` (RN-021) | alterado |
| TIPO | VARCHAR(10) | Não | — | `PECA` ou `SERVICO`, vindo do diagnóstico (RN-016) | novo |
| REFERENCIA_UUID | UUID | Não | ref. lógica Registry | Peça ou serviço de origem | novo |

#### 2.2.3 `pagamentos` (existente)

`ID`, `UUID` (UNIQUE), `ORCAMENTO_UUID` (UNIQUE, FK para orcamentos(UUID)), `VALOR NUMERIC CHECK (> 0)`, `STATUS` (`AGUARDANDO_PAGAMENTO`, `CONFIRMADO`, `CANCELADO`; CHECK), `REFERENCIA_EXTERNA` VARCHAR(255), `CRIADO_EM`, `CONFIRMADO_EM`; CHECK: `STATUS = 'CONFIRMADO'` equivale a referência e data presentes. Como `ORCAMENTO_UUID` é único, **o adendo aprovado gera o próprio pagamento** com o valor do adendo (só os itens novos), sem alterar o pagamento do orçamento original (RN-059, CR-002). Se o adendo volta a pendente por recusa de reserva (RN-043, CR-004), o pagamento dele ainda não pago passa a `CANCELADO` e um novo nasce na reaprovação.

#### 2.2.4 `pedidos_pagamento` (existente)

`ID`, `UUID`, `ORCAMENTO_UUID` (FK), `ORDEM_SERVICO_UUID`, `EXTERNAL_REFERENCE`, `IDEMPOTENCY_KEY`, `MERCADO_PAGO_ORDER_ID` (todos UNIQUE), `VALOR CHECK (> 0)`, `DESCRICAO`, `STATUS` (`PENDENTE`, `AGUARDANDO_PAGAMENTO`, `PAGO`, `FALHA`, `CANCELADO`, `EXPIRADO`, `ESTORNADO`; CHECK), `STATUS_DETAIL`, `QR_DATA` TEXT, `ERRO_MENSAGEM` VARCHAR(500), `CRIADO_EM`, `ATUALIZADO_EM`, `PAGO_EM`, `EXPIRA_EM`, `ULTIMA_SINCRONIZACAO_EM`, `VERSAO` (bloqueio otimista); CHECK de coerência para `PAGO` e `ESTORNADO`.
Regras mapeadas: `ESTORNADO` só a partir de `PAGO` (RN-023 excedente duplicado, RN-026 estorno, RN-004 cancelamento); novo pedido para o mesmo orçamento aprovado após `EXPIRADO` ou `CANCELADO` (RN-025); recusado ou expirado mantém a entrega bloqueada, aguardando pagamento (`STATUS_ENTREGA = NAO_LIBERADA` na OS), e avisa a recepção por WhatsApp, no número configurado no Billing (RN-024, RN-061). A cobrança nasce **ao finalizar a OS**, e o pagamento aprovado libera a entrega (RN-014, RN-022) somente quando o orçamento original e todos os adendos aprovados estão pagos (RN-059); o Billing calcula isso a partir de `pagamentos` e **informa o resultado no `PagamentoConfirmado`** (`entregaLiberada`, nome proposto), sem coluna nova (CR-004).

#### 2.2.5 `outbox_events` (existente / alterado)

Hoje: `ID`, `UUID` UNIQUE, `EVENT_TYPE`, `AGGREGATE_UUID`, `PAYLOAD JSONB`, `OCCURRED_AT`, `STATUS` (`PENDING`, `PUBLISHED`); UNIQUE `(EVENT_TYPE, AGGREGATE_UUID)`; **sem relay** (D-12, C-04). **Alvo:** igualar ao padrão OS/Execution: acrescentar `EVENT_ID` UUID UNIQUE, `ATTEMPTS`, `LAST_ERROR`, `PUBLISHED_AT` e o status `FAILED`; **trocar** o UNIQUE `(EVENT_TYPE, AGGREGATE_UUID)` por UNIQUE `(EVENT_ID)`, porque o mesmo agregado pode gerar mais de um `CobrancaFalhou` ou `PagamentoEstornado` ao longo do tempo (RN-014, RN-026). Índice parcial dos pendentes preservado.

#### 2.2.6 `processed_events` (novo)

`EVENTO_ID` UUID UNIQUE, `TIPO_EVENTO`, `PROCESSADO_EM`. Idempotência do consumo de `DiagnosticoFinalizado`, `OSFinalizada`, `OSCancelada` e `RefazerOrcamentoSolicitado` (proposto, CR-004) (RN-029, RN-043; C-05).

#### 2.2.7 `avisos_whatsapp` (novo, nome proposto, RN-028, CR-004)

Registro dos avisos por WhatsApp que o Billing envia. Existe para que a **falha de envio não desfaça o fato de negócio**: o aviso é registrado, reenviado e, persistindo a falha, vira alerta (RN-028, RN-048). O Billing **não guarda o telefone** (RN-061): o do cliente é consultado no Registry a cada tentativa e o da recepção vem da configuração; o registro só liga o aviso ao cliente por `CLIENTE_UUID`.

| Coluna | Tipo | Obrig. | PK/FK | Descrição |
|---|---|---|---|---|
| ID, UUID | BIGINT identity, UUID | Sim | PK, UNIQUE | — |
| EVENT_ID | UUID | Sim | — | Evento do Billing que originou o aviso (`OrcamentoGerado`, `OrcamentoAprovado`, `OrcamentoExpirado`, `PagamentoConfirmado`, pedido de pagamento recusado ou expirado) |
| TIPO_AVISO | VARCHAR(40) | Sim | — | Nome do evento de origem |
| ORDEM_SERVICO_UUID | UUID | Sim | ref. lógica OS | OS do aviso |
| CLIENTE_UUID | UUID | Não | ref. lógica Registry | Nulo quando o destinatário é a recepção |
| DESTINATARIO | VARCHAR(10) | Sim | — | `CLIENTE` ou `RECEPCAO` |
| STATUS | VARCHAR(20) | Sim | — | `PENDENTE`, `ENVIADO`, `FALHA` (aguarda o próximo reenvio), `FALHA_DEFINITIVA` (3 reenvios esgotados; CHECK) |
| TENTATIVAS | INTEGER | Sim | — | **Reenvios feitos**, padrão 0 (só o envio inicial); `CHECK (TENTATIVAS BETWEEN 0 AND 3)` (máximo de 3 reenvios, RN-028, CR-005) |
| ULTIMO_ERRO | VARCHAR(500) | Não | — | Erro da última tentativa, **sem o telefone** |
| PROXIMA_TENTATIVA_EM | TIMESTAMP | Não | — | Para o job de reenvio: +1 min, +5 min e +15 min após cada falha; nulo em `ENVIADO` e `FALHA_DEFINITIVA` |
| CRIADO_EM, ENVIADO_EM | TIMESTAMP | Sim, Não | — | UTC |

**Índices:** `UNIQUE (EVENT_ID, DESTINATARIO)` (um aviso por evento e destinatário, idempotente com `processed_events`); `(STATUS, PROXIMA_TENTATIVA_EM)` para o job. **Reenvio decidido na CR-005 (RN-028):** além do envio inicial, até **3 reenvios**, após **1, 5 e 15 minutos** (`PROXIMA_TENTATIVA_EM` = instante da falha + 1, 5 ou 15 minutos conforme o número de reenvios já feitos); a lista de intervalos é configuração do Billing com esses valores como padrão. Falhando o 3º reenvio, o aviso vai a `FALHA_DEFINITIVA` e o Billing gera alerta e métrica (RN-048). O fato de negócio nunca é desfeito.

#### 2.2.8 Schema da Evolution API no banco do Billing (RN-028, CR-008)

**Decidido na CR-008 (RN-028):** a Evolution API usa um **schema próprio dentro do banco PostgreSQL do Billing** (a instância RDS do Billing; sem banco à parte e **sem o RDS do monólito**). O schema é isolado do schema de negócio do Billing (`public`): nome **proposto** `evolution_api`, criado pelo Terraform ou pela migration de infraestrutura do Billing, com **usuário de banco dedicado** (proposto) que só acessa esse schema. As tabelas do schema pertencem à Evolution API, que as cria e migra (não são modelo do Mekano e não aparecem nos ER). **Regras:** o Billing não lê nem escreve essas tabelas; a Evolution API não acessa as tabelas de negócio do Billing; a URL de conexão (com o schema) e a senha ficam em segredo (Secrets Manager ou Secret K8s), nunca no repositório. No repositório K8s arquivado a Evolution usa o RDS do monólito: só referência (ADR-019).

**Decisão de armazenamento (Billing):** o pagamento liga ao orçamento, e não à OS (D-10). Sem migração do mock do legado (RN-022, ADR-005).

---

### 2.3 Registry-Service (PostgreSQL 16, Flyway V1 a V5)

Fonte: `reverse/Registry/REVERSE_REPORT_2026-12-17-2359.md` §2 @2305a99. Todas as tabelas têm `ID`, `UUID` UNIQUE, `IS_ACTIVE`, `CREATED_AT`, `UPDATED_AT`, `CREATED_BY`, `UPDATED_BY`, `DELETED_AT`. A exclusão é **lógica** (`IS_ACTIVE = false`, `DELETED_AT`).

#### 2.3.1 `clientes` (existente / alterado)

| Coluna | Tipo | Obrig. | Descrição | Estado |
|---|---|---|---|---|
| NOME | VARCHAR | Sim | — | existente |
| CPF | VARCHAR(11) | Sim | Pessoa física, único identificador do cliente; dígitos verificadores válidos (RN-030, RN-058). O produto não tem cliente pessoa jurídica (ADR-016) | existente |
| EMAIL | VARCHAR | Sim | Só cadastral; **não é usado para aviso** (o aviso é por WhatsApp, RN-028) | existente |
| TELEFONE | VARCHAR(11) | **Sim** (hoje Não) | **Obrigatório** (RN-061, CR-003): o Billing o consulta no Registry (REST) para o aviso por WhatsApp. **Formato decidido (CR-004):** somente dígitos, **10 ou 11, com DDD e sem DDI**; `CHECK (TELEFONE ~ '^[0-9]{10,11}$')`. O sistema **acrescenta `55` ao enviar** (o Billing monta o número com DDI; o Registry guarda sem DDI). Fora do formato (inclusive com DDI, máscara ou espaços): 400 (ERR-017). A migration que o torna `NOT NULL` precisa preencher o seed `V5`, com **número fictício a definir nos dados de teste** (§2.3.3, CR-007) | alterado |
| PERFIS | VARCHAR(30) | **Sim** (proposto) | **Decidido na CR-008 (RN-062):** o perfil do cliente é **só `cliente`, valor único e não editável**. Coluna `PERFIS` (nome proposto; o código atual lê `roles` da view do legado) com `DEFAULT 'cliente'` e `CHECK (PERFIS = 'cliente')`. **Sem API de alteração:** `POST/PUT /clientes` não a expõem e nenhum perfil de equipe pode ser gravado no cadastro do cliente (a lacuna deixada pela ADR-020 fica resolvida: não há valores permitidos nem quem os altere). A função de login lê a coluna e a usa em `groups`, sempre `["cliente"]` | novo (proposto) |
| ENDERECO_LOGRADOURO, _COMPLEMENTO, _CIDADE, _UF, _CEP | VARCHAR | conforme V1 | — | existente |
| ENDERECO_NUMERO, ENDERECO_BAIRRO | VARCHAR | **Não** | Opcionais (RN-035; diverge do legado, D-24). Verificar na V1 se já aceitam nulo | existente |

**Check constraints (alvo):** `CPF IS NOT NULL`; `TELEFONE IS NOT NULL AND TELEFONE ~ '^[0-9]{10,11}$'` (RN-061, CR-004); `PERFIS = 'cliente'` (CHECK de valor único, RN-062, CR-008; coluna nova, proposta, com `DEFAULT 'cliente'`). Sem CHECK de PF/PJ: `TIPO_PESSOA`, `CNPJ`, o CHECK PF/PJ e o índice `ux_clientes_cnpj_active` não existem (ADR-016).
**Índices:** `ux_clientes_cpf_active (CPF) WHERE IS_ACTIVE` (existente; RN-058, D-24: único entre ativos); `(NOME)`, `(EMAIL)`.
**ADR-012, ADR-016 e ADR-018:** a função de login lê esta tabela e **só a pessoa física faz login, por CPF**. `CPF` é coluna própria. A credencial da função é somente leitura; as colunas lidas estão em §2.3.4. Qualquer mudança neste esquema afeta a função.
**RN-032 (inativação em cascata)** não cria coluna: ao inativar o cliente, o serviço inativa seus veículos na mesma transação; reativar veículo exige cliente ativo.

#### 2.3.2 `clientes_correcoes_documento` (novo, RN-034)

| Coluna | Tipo | Obrig. | PK/FK | Descrição |
|---|---|---|---|---|
| ID | BIGINT identity | Sim | PK | — |
| CLIENTE_UUID | UUID | Sim | FK para clientes(UUID) | — |
| VALOR_ANTERIOR | VARCHAR(11) | Sim | — | CPF antes da correção |
| VALOR_NOVO | VARCHAR(11) | Sim | — | Valor validado e único entre ativos |
| CORRIGIDO_POR | VARCHAR(100) | Sim | — | Administrador (claim do JWT) |
| CORRIGIDO_EM | TIMESTAMP | Sim | — | UTC |

Somente inserção. REQUIREMENTS §9 deixava a tabela "A definir". A RN-034 (CR-003, ADR-016) manda o administrador corrigir **só o CPF**, então a tabela não tem coluna `CAMPO` (removida junto com o CNPJ). `VALOR_ANTERIOR` e `VALOR_NOVO` são sempre CPF. O nome da tabela é mantido.

#### 2.3.3 `veiculos`, `pecas`, `servicos` (existentes)

| Tabela | Colunas de negócio | Constraints / índices |
|---|---|---|
| `veiculos` | `CLIENTE_UUID` (FK para clientes(UUID)), `PLACA` VARCHAR(8), `MARCA`, `MODELO`, `ANO` | `ux_veiculos_placa_active (PLACA) WHERE IS_ACTIVE`; exige cliente ativo na criação e na reativação (RN-032; D-24) |
| `pecas` | `CODIGO`, `DESCRICAO`, `VALOR_UNITARIO NUMERIC(12,2)` | `CHECK (VALOR_UNITARIO > 0)` (RN-021); `ux_pecas_codigo_active (CODIGO) WHERE IS_ACTIVE`. **Sem saldo, reserva ou mínimo** (pertencem ao Supplies, D-16) |
| `servicos` | `NOME`, `DESCRICAO` (opcional), `VALOR_UNITARIO NUMERIC(12,2)` | `CHECK (VALOR_UNITARIO > 0)` (RN-021); `ux_servicos_nome_active (NOME) WHERE IS_ACTIVE` |

A consulta por identificador devolve o registro **inclusive inativo**, com `IS_ACTIVE` (RN-033; o `findById` já não filtra por ativo). O seed `V5` (1 cliente, 1 veículo, 2 serviços, 2 peças com UUIDs fixos coincidentes com os do Supplies, C-10) é aceito em todos os ambientes (ADR-003) e **precisa ganhar o telefone do cliente** (RN-061), com 10 ou 11 dígitos e DDD. **Decidido na CR-007 (PEND-013):** é um **número fictício a definir nos dados de teste**; **proposto:** `11999990001` (11 dígitos, DDD 11, fictício), para a migration `NOT NULL` e para os testes do aviso por WhatsApp. O seed também precisa do valor de `PERFIS` do cliente (`cliente`, o padrão da coluna, §2.3.1) e do **primeiro administrador** da tabela de equipe (§2.3.5; decidido na CR-008, ADR-003).

#### 2.3.4 Leitura do login sobre `clientes` (RN-062; ADR-012, ADR-018, ADR-020) — sem tabela nova; coluna de perfis proposta

A função de login do Mekano-Serverless **lê** o cadastro de clientes do banco do Registry, com credencial **somente leitura** e `SELECT` limitado às colunas abaixo. **Não se cria tabela nem view de login**: a leitura usa a tabela `clientes`, que **ganha a coluna de perfis** (proposta, §2.3.1).

| Coluna lida | Uso no login | Código atual (campo da view `auth_customer_view`) |
|---|---|---|
| UUID | Vira o `sub` do token (UUID do cliente) | `customer_id` |
| CPF | Chave da busca (CPF normalizado, 11 dígitos) | `cpf` |
| NOME | Vira o claim `name` do token (ADR-018) | `display_name` |
| IS_ACTIVE (e `DELETED_AT`) | Status do cliente: só cliente ativo recebe token; cliente inativo e CPF inexistente recebem a mesma recusa | `status` (`ATIVO` ou `ACTIVE`) |
| PERFIS (**proposto**, valor único `cliente`) | Vira o claim `groups` do token, sempre `["cliente"]` (RN-062, CR-008) | `roles` |

- **Fora da leitura:** `TELEFONE`, `EMAIL`, endereço e as demais colunas.
- **Perfis (RN-062, CR-008; ADR-020 ajustada):** o perfil do cliente é **só `cliente`, não editável**. A função lê a coluna `PERFIS` (proposta) e a usa em `groups`; como a coluna só admite `cliente` (CHECK) e não há API de alteração, **não existe elevação de privilégio por perfil** a partir do cadastro do cliente. O código atual lê uma coluna `roles` da view (sempre `['cliente']`) e assume `["cliente"]` se vier nula; o Registry não tem a coluna, então a migration a cria com o padrão e o CHECK. Task de banco no Registry: feature RN-062.
- **Divergência do código (D-60, D-61):** a função procura o RDS `mekano-<env>` do monólito e a view `auth_customer_view`, definida só como migration do monólito (V40); o Registry não tem a view. Quem cria a leitura no banco do Registry (view ou consulta direta a `clientes`) **não está decidido**.
- **Cuidado de esquema:** mudança em `NOME`, `CPF`, `UUID`, `IS_ACTIVE` ou `PERFIS` de `clientes` afeta o login.

#### 2.3.5 `usuarios_equipe` (novo, **proposto**, RN-063, CR-007, CR-008)

Cadastro dos integrantes da equipe (mecânico, recepção, almoxarife e administrador) que **entram com usuário e senha cadastrados no Registry** (RN-063). A RN não define tabela nem colunas: nome e colunas abaixo são **propostos** nesta tradução. A função de login lê só as colunas de login, com a **mesma credencial somente leitura** do cliente: **decidido na CR-008 (RN-063)**, a exceção da ADR-012 se estende a esta tabela. **Quem cadastra:** o **administrador**, pelo endpoint do Registry `POST /usuarios-equipe` (proposto; `API_CONTRACTS.md` §4.11). O **primeiro administrador nasce do seed** do Registry (ADR-003; risco aceito: senha de demonstração conhecida, só dados fictícios), que o insere com o **hash** da senha.

| Coluna | Tipo | Obrig. | PK/FK | Descrição |
|---|---|---|---|---|
| ID | BIGINT identity | Sim | PK | Interna |
| UUID | UUID | Sim | UNIQUE | Vira o `sub` do token de equipe (proposto) |
| USUARIO | VARCHAR(50) | Sim | UNIQUE entre ativos | Nome de usuário informado no login (campo `usuario`, proposto) |
| NOME | VARCHAR(150) | Sim | — | Vira o claim `name` (proposto) |
| SENHA_HASH | VARCHAR(255) | Sim | — | **Só o hash** da senha, com sal; **nunca a senha em claro** nem criptografia reversível. Algoritmo de hash: a definir na task |
| PERFIL | VARCHAR(30) | Sim | — | `recepcionista`, `mecanico`, `almoxarife` ou `administrador` (CHECK; valores de `groups` da `SECURITY.md` §2.1). Perfil de equipe só existe aqui, **nunca em `clientes`** (RN-062) |
| IS_ACTIVE, CREATED_AT, UPDATED_AT, CREATED_BY, UPDATED_BY, DELETED_AT | — | Sim (`DELETED_AT` não) | — | Auditoria padrão do Registry (§2.3); só usuário ativo recebe token |

**Índices:** `ux_usuarios_equipe_usuario_active (USUARIO) WHERE IS_ACTIVE` (proposto). **Fora da leitura do login:** `ID` e as colunas de auditoria. Os **segredos dos serviços** (identificador e segredo) **não ficam em tabela**: ficam no Secrets Manager (`SECURITY.md` §1.2). **Seed do primeiro administrador (ADR-003, CR-008):** a migration de seed do Registry insere um usuário `administrador` (usuário e senha de demonstração a definir na task; no banco, **só o hash**). **Sem definição** (a CR-008 não os trata): troca e recuperação de senha, e edição e inativação de usuários da equipe (`ARCHITECTURE.md` §9.3).

**Decisão de armazenamento (Registry):** PostgreSQL, por exigir unicidade parcial e integridade referencial (ADR-009). A exclusão só procede sem OS pendente (RN-031): a verificação é uma **consulta REST à OS** antes de excluir (sem acesso ao banco da OS, RN-051), e a recusa é 409 (ADR-004).

---

### 2.4 Supplies-Service (PostgreSQL 16, Flyway V1 a V6)

Fonte: `reverse/Supplies/REVERSE_REPORT_2026-12-17-2030.md` §2 @1b286b3. Dono de saldo, reserva, mínimo, requisição de compra e NF de entrada.

#### 2.4.1 `estoque` (existente)

`ID`, `UUID`, `PECA_UUID` UNIQUE (ref. lógica Registry), `SALDO_ATUAL BIGINT`, `SALDO_RESERVADO BIGINT`, `ESTOQUE_MINIMO BIGINT` (nulo permitido), `VERSION`, `CREATED_AT`, `UPDATED_AT`, `CREATED_BY`, `UPDATED_BY`.
CHECKs: `SALDO_ATUAL >= 0`, `SALDO_RESERVADO >= 0`, `ESTOQUE_MINIMO IS NULL OR ESTOQUE_MINIMO >= 0`, `VERSION >= 0`. Sem CHECK `SALDO_RESERVADO <= SALDO_ATUAL` (reserva sem saldo é aceita: RN-011). `DISPONIVEL = SALDO_ATUAL - SALDO_RESERVADO` **pode ser negativo** enquanto houver reserva pendente.
**Reserva pendente (RN-011, CR-002):** é registrada **no Supplies, no ledger**: o pedido de reserva chega por **evento da OS** (`ReservaPecasSolicitada`, nome proposto) e o movimento `RESERVA` é aceito mesmo sem saldo, deixando o disponível negativo; a requisição `ORDEM_SERVICO` aberta pela quantidade faltante se liga à OS por `OS_UUID`. Não há coluna nova nem marca no item da OS. O evento é aplicado em uma transação (tudo ou nada, RN-010) com `processed_events`.
**Recusa da reserva (RN-043, CR-003):** se a peça não existe ou está inativa no Registry, o Supplies recusa a reserva, desfaz os itens já reservados do pedido (RN-010) e publica `ReservaPecasRecusada` (nome proposto) em `outbox_events` (§2.4.6); a OS então volta a Aguardando aprovação e o Billing refaz o orçamento (§2.2.1; na recusa vinda de adendo com a OS Em execução, a OS não muda e só o adendo volta a pendente, RN-043, CR-004).
Regras (alvo): a solicitação de compra abre quando `DISPONIVEL < ESTOQUE_MINIMO`, com `ESTOQUE_MINIMO > 0` e peça ativa no Registry (RN-038, ADR-014; o código usa `<=` e não confere "ativa", D-17); o almoxarife define e altera o mínimo pela API (hoje só o seed, D-17) e cada movimentação reavalia. **Se já houver requisição de estoque mínimo pendente (`ABERTA` ou `ENVIADA`) para a peça, nenhuma outra é aberta** (RN-038, CR-005; índice em §2.4.3).

#### 2.4.2 `movimentos_estoque` (existente, ledger)

`TIPO` (`CREDITO`, `DEBITO`, `RESERVA`, `LIBERACAO`, `CONSUMO`), `QUANTIDADE > 0`, `SALDO_ATUAL_APOS`, `SALDO_RESERVADO_APOS`, `ORIGEM` (`NF_ENTRADA`, `NF_ENTRADA_CANCELAMENTO`, `REQUISICAO_COMPRA`, `SEED`, `AJUSTE`, `EXTERNO`), `REFERENCIA_UUID` (OS, NF), `IDEMPOTENCY_KEY` VARCHAR(200) UNIQUE; sem FK para `estoque` (liga por `PECA_UUID`, com índice).
Uso alvo: reserva = `RESERVA`, baixa definitiva = `CONSUMO` e liberação = `LIBERACAO`, todos disparados por **eventos da OS** (RN-011, RN-036); **desfazer a baixa** quando a OS volta por falha de cobrança (RN-014) = `CREDITO` (`ORIGEM = EXTERNO`) seguido de `RESERVA` (proposto; chave de idempotência com o `eventId` do `OSFinalizada`, porque a OS pode finalizar mais de uma vez); devolução de peças consumidas ao cancelar OS em execução = `CREDITO` com `ORIGEM = EXTERNO` e chave `os:{osUuid}:devolucao:{pecaUuid}` (RN-004); baixa manual = `DEBITO` com `ORIGEM = AJUSTE`, **somente almoxarife** (RN-037).

#### 2.4.3 `requisicoes_compra` e `itens_requisicao_compra` (existentes / alteradas)

| Coluna | Tipo | Obrig. | Descrição | Estado |
|---|---|---|---|---|
| ID, UUID | BIGINT, UUID | Sim | — | existente |
| STATUS | VARCHAR | Sim | `ABERTA`, `ENVIADA`, `COMPRA_APROVADA`, `PRODUTO_RECEBIDO`, `CANCELADA` (CHECK). Sequência de negócio **pendente, aprovada, recebida** (RN-044, CR-002). **Mapeamento decidido (CR-003, RN-044):** pendente = `ABERTA` ou `ENVIADA`; aprovada = `COMPRA_APROVADA`; recebida = `PRODUTO_RECEBIDO`. `COMPRA_APROVADA` hoje não tem criador (D-19); alvo: só o administrador a atinge, a partir de pendente (RN-060), e ela precede o recebimento da NF, que leva a recebida (RN-044) | existente |
| MOTIVO | VARCHAR | Sim | `ESTOQUE_MINIMO`, `ORDEM_SERVICO` (CHECK) | existente |
| OS_UUID | UUID | Não | OS que gerou a requisição quando `MOTIVO = ORDEM_SERVICO` (RN-044, quantidade faltante). Ref. lógica OS | novo |
| PECA_UUID | UUID | Não | **Proposto (CR-005, RN-038):** peça da requisição automática quando `MOTIVO = ESTOQUE_MINIMO` (uma requisição por peça); nulo nas demais. Existe para permitir o índice único parcial abaixo, que não pode cruzar `itens_requisicao_compra`. Ref. lógica Registry | novo |
| OBSERVACAO | VARCHAR(255) | Não | — | existente |
| APROVADO_POR, APROVADO_EM | VARCHAR(100), TIMESTAMP | Não | Administrador que aprovou (RN-060) | novo |
| CREATED_AT, UPDATED_AT, CREATED_BY, UPDATED_BY | — | — | Auditoria | existente |

`itens_requisicao_compra`: `REQUISICAO_UUID` FK para requisicoes_compra(UUID), `PECA_UUID`, `PECA_CODIGO`, `PECA_DESCRICAO` (snapshot), `VALOR_UNITARIO NUMERIC(12,2)`, `QUANTIDADE`; UNIQUE `(REQUISICAO_UUID, PECA_UUID)`; `CHECK (QUANTIDADE > 0)`, `CHECK (VALOR_UNITARIO > 0)`. O **limite de 100 itens por requisição** é validação de aplicação (RN-045, 400 com mensagem clara).
**Índice único parcial (proposto, CR-005, RN-038):** `ux_requisicoes_minimo_pendente (PECA_UUID) WHERE MOTIVO = 'ESTOQUE_MINIMO' AND STATUS IN ('ABERTA','ENVIADA')` garante **no máximo uma requisição pendente por estoque mínimo por peça**. O serviço também verifica antes de abrir (consulta por peça, pendente) e, ao perder a corrida para o índice, trata a violação como "já há pendente" e não abre outra, **sem erro para o chamador da movimentação**. A requisição deixa de contar quando sai de pendente (`COMPRA_APROVADA`, `PRODUTO_RECEBIDO`, `CANCELADA`); a reavaliação da movimentação seguinte pode abrir nova se o saldo continuar abaixo do mínimo.

#### 2.4.4 `nf_entradas` (existente / alterada)

| Coluna | Tipo | Obrig. | Descrição | Estado |
|---|---|---|---|---|
| ID, UUID | BIGINT, UUID | Sim | — | existente |
| REQUISICAO_UUID | UUID | Sim | FK para requisicoes_compra(UUID) | existente |
| CHAVE_ACESSO | CHAR(44) | Sim | UNIQUE | existente |
| FORNECEDOR_NOME | VARCHAR(150) | Sim | Fornecedor (RN-041); a nota **não tem CNPJ** (RN-041, ADR-016) | novo |
| VALOR_TOTAL | NUMERIC(12,2) | Sim | `CHECK (> 0)`; **deve igualar a soma de QUANTIDADE x VALOR_UNITARIO dos itens da requisição** (RN-041, validação de aplicação) | existente |
| STATUS | VARCHAR | Sim | `ATIVA`, `CANCELADA` | existente |
| MOTIVO_CANCELAMENTO, DATA_CANCELAMENTO | VARCHAR(255), TIMESTAMP | Não | — | existente |

**Índices:** o atual `ix_nf_entradas_requisicao (REQUISICAO_UUID)` **não é único** (D-20). **Alvo:** `ux_nf_entradas_requisicao_ativa (REQUISICAO_UUID) WHERE STATUS = 'ATIVA'` (RN-040: nova NF só após cancelar a anterior). Cancelar NF estorna (`DEBITO`, `NF_ENTRADA_CANCELAMENTO`) e recusa com 409 se o disponível ficar abaixo de zero (RN-042).

#### 2.4.5 `processed_events` (novo)

`EVENTO_ID` UUID UNIQUE, `TIPO_EVENTO`, `PROCESSADO_EM`. Idempotência do consumo de `ReservaPecasSolicitada` (proposto), `OSFinalizada`, `OSCancelada` e `OsTransitioned` (RN-011, RN-014, RN-036). O Supplies passa a ter consumidor SQS (hoje "sem broker"; ADR-010 manda atualizar a documentação "sem saga").

#### 2.4.6 `outbox_events` (novo, nome proposto)

O Supplies passa a **publicar** um evento (`ReservaPecasRecusada`, nome proposto) em `os-inbound.fifo`, o que exige outbox transacional como OS e Execution: `EVENT_ID` UUID UNIQUE, `AGGREGATE_ID` (= OS_UUID, usado como `MessageGroupId`), `EVENT_TYPE`, `PAYLOAD` TEXT, `STATUS` (`PENDING`, `PUBLISHED`, `FAILED`), `ATTEMPTS`, `LAST_ERROR`, `PUBLISHED_AT`, `CREATED_AT`; índice `(STATUS, CREATED_AT)`. Gravada na mesma transação que desfaz a reserva (RN-043; RN-049).

**Decisão de armazenamento (Supplies):** estoque separado do catálogo (D-16); peça inexistente ou inativa no Registry recusa movimentos e consultas (RN-043; hoje só confere ao criar requisição). O Registry limita o lote a 100 UUIDs, o que o Supplies deve tratar (C-03).

---

### 2.5 Execution-Service (DynamoDB, ADR-009 e RN-051)

Fonte: modelo relacional atual `reverse/Execution/REVERSE_REPORT_2026-12-17-2350.md` §2 @45230a7 (PostgreSQL e Flyway), **a ser substituído**. O Execution guarda a fila e o histórico em DynamoDB e **mantém o outbox transacional** (via `TransactWriteItems`). É mudança relevante de código e infraestrutura (o Execution hoje não tem Terraform nem CD). Modelo definido após a RN-057 (pausa interna). Capacidade sugerida: on-demand, criptografia em repouso e PITR ligado (backup, REQUIREMENTS §10).

#### 2.5.1 Tabela `execucoes` (uma por OS)

**Chave:** `OS_UUID` (S) como partition key, sem sort key (substitui o UNIQUE `os_uuid` do modelo relacional).

| Atributo | Tipo | Descrição |
|---|---|---|
| OS_UUID | S | PK |
| EXECUCAO_UUID | S | Identificador público da execução |
| STATUS | S | 10 estados: `AGUARDANDO_DIAGNOSTICO`, `EM_DIAGNOSTICO`, `AGUARDANDO_APROVACAO`, `AGUARDANDO_REPARO`, `EM_REPARO`, `PAUSADA`, `FINALIZACAO_SOLICITADA`, `FINALIZADA`, `FALHA_FINALIZACAO`, `CANCELADA` |
| STATUS_ANTERIOR_PAUSA | S | Obrigatório quando `PAUSADA` (regra de aplicação; substitui o CHECK) |
| FASE | S | `DIAGNOSTICO`, `REPARO`, `ENCERRAMENTO` |
| PRIORIDADE | N | 0 a 9, padrão 5, manual. **Continua valendo** e ordena **dentro de cada status, antes da data** (RN-013, CR-002). **9 é a prioridade mais alta** (decidido na CR-007, PEND-012): a OS de prioridade 9 vem primeiro dentro do status |
| CLIENTE_UUID, VEICULO_UUID, MECANICO_UUID | S | Identificadores opacos (sem consulta ao Registry) |
| DESCRICAO_PROBLEMA, ULTIMA_OBSERVACAO, MOTIVO_PAUSA, MOTIVO_CANCELAMENTO | S | Texto livre |
| ENTROU_EM, DIAGNOSTICO_INICIADO_EM, DIAGNOSTICO_FINALIZADO_EM, REPARO_INICIADO_EM, FINALIZACAO_SOLICITADA_EM, FINALIZADA_EM, CANCELADA_EM | S (ISO-8601 UTC) | Carimbos. O tempo pausado **fica incluído** no tempo médio (RN-057) |
| FILA_STATUS | S | Presente **só enquanto a OS está na fila** (ausente em `FINALIZACAO_SOLICITADA`, `FALHA_FINALIZACAO`, `FINALIZADA`, `CANCELADA` e entregue; RN-013, CR-007): `EM_EXECUCAO`, `AGUARDANDO_EXECUCAO`, `AGUARDANDO_APROVACAO`, `EM_DIAGNOSTICO`, `RECEBIDA` (RN-013) |
| FILA_ORDEM | S | `<PRIORIDADE_ORDEM>#ENTROU_EM#OS_UUID`: prioridade, depois a mais antiga primeiro. `PRIORIDADE_ORDEM` é um dígito escolhido para que a ordem crescente da chave dê a ordem da RN-013: como **9 é a mais alta** (CR-007), `PRIORIDADE_ORDEM = 9 - PRIORIDADE` (proposto), de modo que a prioridade 9 vem primeiro. Alterar a prioridade (`PATCH /fila/{osUuid}/prioridade`) **regrava** `FILA_ORDEM` |
| FINALIZACAO_EVENT_ID | S | `eventId` do `ExecucaoFinalizada` da finalização solicitada, **mantido para o reprocessamento reutilizar o mesmo evento** (RN-008) sem varrer o outbox; limpo ao reabrir a execução (RN-014). Atributo acrescentado na implementação da onda 6 (20/12/2026), registrado aqui |
| VERSION | N | Bloqueio otimista (`ConditionExpression`) |
| CREATED_AT, UPDATED_AT, CREATED_BY, UPDATED_BY | S | Auditoria; hoje o operador é sempre `system` |

**Índices globais secundários:**
- `gsi_fila`: PK `FILA_STATUS`, SK `FILA_ORDEM`. Índice **esparso**. A fila (RN-013) é a leitura de 5 partições na ordem fixa `EM_EXECUCAO`, `AGUARDANDO_EXECUCAO`, `AGUARDANDO_APROVACAO`, `EM_DIAGNOSTICO`, `RECEBIDA`, cada uma por SK crescente (prioridade e, em seguida, a mais antiga). Finalizadas, entregues e as execuções em `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` ficam de fora por não terem o atributo.
- `gsi_status`: PK `STATUS`, SK `ENTROU_EM` (listagem por status).
- `gsi_mecanico`: PK `MECANICO_UUID`, SK `ENTROU_EM`.

**Mapeamento RN-013 a partir dos estados do Execution:** `RECEBIDA` vem de `AGUARDANDO_DIAGNOSTICO`; `EM_DIAGNOSTICO` de si mesmo; `AGUARDANDO_APROVACAO` de si mesmo; `AGUARDANDO_EXECUCAO` de `AGUARDANDO_REPARO` (OS aprovada, antes de iniciar; mapeamento **proposto**); `EM_EXECUCAO` de `EM_REPARO` e `PAUSADA`. **Decidido na CR-007 (PEND-012):** `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` **ficam fora da fila**: ao entrar nesses estados o Execution remove `FILA_STATUS` e `FILA_ORDEM` (histórico com a origem do comando ou do evento); se a execução for reaberta em `EM_REPARO` (compensação abaixo), ela **volta à fila** em `EM_EXECUCAO`, com `FILA_ORDEM` regravado e a `PRIORIDADE` preservada (a data de entrada na fila nessa volta não foi decidida; manter o `ENTROU_EM` original é o proposto).

**Volta da OS a Aguardando aprovação (RN-043, CR-004):** ao reconciliar o `OsTransitioned` de `AGUARDANDO_EXECUCAO` para `AGUARDANDO_APROVACAO` (recusa de reserva), o Execution **tira a OS da fila**: grava o histórico (origem `RECONCILIACAO`), leva `STATUS` de `AGUARDANDO_REPARO` a `AGUARDANDO_APROVACAO` e **remove `FILA_STATUS` e `FILA_ORDEM`** (item fora do `gsi_fila`; a transição `AGUARDANDO_REPARO` para `AGUARDANDO_APROVACAO` passa a existir só por reconciliação, nunca por comando). **Na reaprovação** (`OsTransitioned` de `AGUARDANDO_APROVACAO` para `AGUARDANDO_EXECUCAO`) o Execution **recria** a OS na fila: `STATUS = AGUARDANDO_REPARO`, `FILA_STATUS = AGUARDANDO_EXECUCAO` e `FILA_ORDEM` regravado; a `PRIORIDADE` manual é preservada e **`ENTROU_EM` passa a ser o instante da recriação** (decidido na CR-005, RN-013 e RN-043): a OS reaprovada vai para o fim da fila do seu status, dentro da mesma prioridade, e `FILA_ORDEM` é regravada com o novo `ENTROU_EM`. A recusa vinda de adendo com a OS `EM_EXECUCAO` não gera `OsTransitioned` e **não afeta** a execução nem a fila.

**Compensação da RN-014:** quando a OS volta de `FINALIZADA` por falha de cobrança, a execução **reabre em `EM_REPARO`** (origem `RECONCILIACAO` no histórico) e o item volta à fila em `EM_EXECUCAO` (`ARCHITECTURE.md` §5.3).

#### 2.5.2 Tabela `execucao_eventos` (histórico imutável)

**Chave:** PK `OS_UUID` (S), SK `OCORRIDO_EM_SEQ` (S) = `<ISO-8601 UTC>#<sequência>`. Somente `PutItem` com `attribute_not_exists` (append-only).

| Atributo | Tipo | Descrição |
|---|---|---|
| TIPO_EVENTO | S | 13 valores (lista no CHECK de `V2__create_execucao_eventos.sql` @45230a7) |
| ORIGEM | S | `EVENTO_OS`, `COMANDO_API`, `RECONCILIACAO`, `SISTEMA` |
| STATUS_ANTERIOR, STATUS_NOVO, FASE_ANTERIOR, FASE_NOVA | S | — |
| OBSERVACAO, PAYLOAD | S | Descrição e itens do diagnóstico |
| OPERADOR | S | Hoje sempre `system`; alvo: usuário e perfil do token |

#### 2.5.3 Tabela `outbox_events`

PK `EVENT_ID` (S). Atributos: `AGGREGATE_ID` (= OS_UUID, usado como `MessageGroupId`), `EVENT_TYPE`, `PAYLOAD`, `STATUS` (`PENDING`, `PUBLISHED`, `FAILED`), `ATTEMPTS`, `LAST_ERROR`, `CREATED_AT`, `PUBLISHED_AT`, `TTL` (retenção após publicação). GSI `gsi_pendentes`: PK `STATUS_PENDENTE` (atributo presente só quando `PENDING`), SK `CREATED_AT`; o relay lê só pendentes. Gravada na **mesma `TransactWriteItems`** que atualiza `execucoes` (outbox transacional preservado).

#### 2.5.4 Tabela `processed_events`

PK `EVENTO_ID` (S); `TIPO_EVENTO`, `PROCESSADO_EM`, `TTL`. Idempotência de entrada via `Put` condicional dentro da mesma transação da mudança de estado.

**Decisão de armazenamento (Execution):** DynamoDB, porque o domínio é por chave (`OS_UUID`), a fila é ordenada por status e idade, o histórico é append-only, não há join e os dados são exclusivos do serviço (ADR-009). Rejeitado: manter PostgreSQL (não atende ao requisito de banco não relacional, RN-051). Efeito: perdem-se CHECKs; as regras de transição (`ARCHITECTURE.md` §5) passam a ser validadas só na aplicação.

### 2.6 Mekano-Serverless: tentativas de login (DynamoDB, **proposto**, RN-064, CR-008)

A RN-064 manda bloquear por 15 minutos após 5 tentativas erradas, por CPF ou usuário **e** por origem. A função de login **não tem banco próprio** e a credencial dela no Registry é somente leitura (ADR-012), então o contador **não pode ficar no Registry**. **Alvo proposto** (a RN não define onde guardar): uma tabela DynamoDB da própria função, provisionada pelo repositório Mekano-Serverless, com TTL. Alternativas consideradas: gravar no Registry (rejeitada: quebraria o somente leitura e acoplaria a função mais ao banco do Registry); limitar só no gateway (rejeitada: não distingue CPF ou usuário nem dá o bloqueio de 15 minutos exato).

Tabela `login_tentativas` (nome proposto):

| Atributo | Tipo | Obrig. | Descrição |
|---|---|---|---|
| CHAVE | S (PK) | Sim | `CPF#<hash>`, `USUARIO#<hash>` ou `ORIGEM#<hash>`. O hash é **HMAC-SHA256** do valor com segredo da função (Secrets Manager): **CPF e usuário nunca ficam em claro** na tabela. Uma tentativa errada atualiza **dois itens** (o do CPF ou usuário e o da origem) |
| TENTATIVAS | N | Sim | Tentativas erradas seguidas; vai a 0 no login bem-sucedido e quando o item expira |
| BLOQUEADO_ATE | S (ISO 8601 UTC) | Não | Preenchido na 5ª tentativa errada (instante + 15 minutos); enquanto no futuro, a função recusa a tentativa **sem consultar o Registry** e **mesmo com credencial correta** |
| ATUALIZADO_EM | S | Sim | Instante da última tentativa errada |
| TTL | N (epoch) | Sim | Última tentativa errada + 15 minutos (item sem bloqueio) ou `BLOQUEADO_ATE` (item bloqueado); o DynamoDB remove depois |

**Regras propostas (interpretações desta tradução, a confirmar):** (1) os dois contadores são **independentes** e **qualquer um** que chegue a 5 bloqueia (por isso a tentativa errada atualiza os dois); (2) conta a tentativa que termina em `401 AUTHENTICATION_FAILED` (CPF inexistente, cliente inativo, usuário ou senha errados), **inclusive para CPF ou usuário que não existem**, para não permitir descobrir o que existe; erro de formato (`400`) não conta; (3) o contador é **por inatividade**: 15 minutos sem erro o zeram, e o bloqueio dura 15 minutos a partir da 5ª tentativa errada, sem renovar por novas tentativas durante o bloqueio; (4) o login do **serviço** (identificador e segredo) é limitado só pela **origem** (a RN fala de CPF ou usuário; interpretação); (5) **origem** = IP de origem informado pelo gateway da função. Sem tabela no PostgreSQL; sem `INSERT` na credencial do Registry. Escrita atômica com `UpdateItem` condicional.

**Decisão de armazenamento (Serverless):** DynamoDB, por ser acesso por chave com expiração automática e sem junção, e para não dar escrita à credencial do Registry (ADR-009, RN-051).

---

## 3. Decisões de armazenamento (resumo)

| Opção | Status | Motivo |
|---|---|---|
| Banco próprio por serviço, sem acesso cruzado | **Adotada** | RN-051; referências entre serviços só por UUID lógico |
| PostgreSQL em OS, Billing, Registry e Supplies | **Adotada** | Unicidade, transação e integridade referencial (ADR-009) |
| DynamoDB no Execution | **Adotada** | Requisito de banco não relacional (ADR-009, RN-051) |
| Leitura do banco do Registry pela função de login | **Adotada (exceção)** | ADR-012, ampliada pela ADR-018 e **estendida na CR-008 à tabela `usuarios_equipe`** (RN-063); credencial somente leitura limitada a UUID, CPF, nome, status e perfil do cliente (§2.3.4) e às colunas de login de `usuarios_equipe` (§2.3.5); sem CNPJ (ADR-016, que substitui a ADR-015); sem tabela de login |
| Tentativas de login (RN-064) | **Proposta (CR-008)** | DynamoDB `login_tentativas` da função, com TTL, fora do Registry (§2.6) |
| Schema da Evolution API | **Adotada (RN-028, CR-008)** | Schema próprio no banco do Billing, isolado do schema de negócio (§2.2.8) |
| Usuários da equipe no Registry; segredos de serviço no Secrets Manager | **Adotada (RN-063, CR-007, CR-008); tabela e colunas propostas** | Senha só como hash; cadastro pelo administrador e primeiro administrador no seed (ADR-003); identificador e segredo de serviço fora do banco |
| Migração de dados do monólito | Rejeitada | ADR-005 |
| Tabela de auditoria da OS (`os_status_historico`) | **Adotada** | RN-006; D-28 |
| Tabela de nota fiscal de serviço | Rejeitada | ADR-013 |
| Colunas de LGPD/anonimização | Rejeitada | ADR-007 |

## 4. Cobertura das RNs de dados

| RN | Destino neste documento |
|---|---|
| RN-001, RN-002, RN-003 | §2.1.1 (`STATUS`, `STATUS_ENTREGA`; a Cancelada vai a Entregue sem liberação, CR-005) |
| RN-005 | §2.1.1 (`CLIENTE_UUID`, `VEICULO_UUID`); validação via Registry |
| RN-006 | §2.1.3 |
| RN-012 | §2.1.1 (`ORCAMENTO_UUID`) |
| RN-013, RN-057 | §2.1.1, §2.5.1 (`ENTROU_EM` da recriação é o instante novo, CR-005; 9 é a prioridade mais alta e os estados de finalização ficam fora da fila, CR-007) |
| RN-016, RN-017, RN-018, RN-019, RN-020, RN-059 | §2.2.1, §2.2.2, §2.2.3; RN-020 também §2.1.2 (`ORCAMENTO_ORIGEM_UUID`, CR-005) |
| RN-021 | §2.1.2, §2.2.2, §2.3.3 |
| RN-022 a RN-026 | §2.1.1 (`STATUS_ENTREGA`), §2.2.3, §2.2.4 |
| RN-062 | §2.3.1 e §2.3.4 (leitura do login sobre `clientes`; coluna `PERFIS` proposta, com CHECK de valor único `cliente` e sem API de alteração, CR-008) |
| RN-063 | §2.3.5 (`usuarios_equipe`, proposta; senha só como hash; cadastro pelo administrador, primeiro administrador no seed, leitura pelo login com a mesma credencial somente leitura, CR-008); segredos de serviço fora do banco, `SECURITY.md` §1.2 |
| RN-064 | §2.6 (`login_tentativas`, DynamoDB da função, proposta; CR-008) |
| RN-030, RN-034, RN-035, RN-058, RN-061 | §2.3.1, §2.3.2, §2.3.3, §2.4.4 (CPF único; telefone obrigatório, 10 ou 11 dígitos, CHECK; telefone fictício do seed `V5` proposto: `11999990001`, CR-007) |
| RN-031, RN-032, RN-033 | §2.3.1, §2.3.3; RN-031 também §2.1.2 (índice por `REFERENCIA_UUID`, CR-005) |
| RN-036 a RN-045, RN-060 | §2.4 (RN-043: §2.4.1, §2.4.6; efeitos em §2.1.1, §2.1.2, §2.2.1 e §2.5.1, CR-004 e CR-005; RN-038: índice único de pendente, §2.4.3, CR-005) |
| RN-008, RN-047, RN-048 | `outbox_events` e `processed_events` (§2.1.4, §2.2.5, §2.2.6, §2.4.5, §2.5.3, §2.5.4) |
| RN-028 | §2.2.7 (`avisos_whatsapp`: registro, 3 reenvios após 1, 5 e 15 minutos e falha definitiva; o Billing não guarda telefone, §2.2.1) e §2.2.8 (schema próprio da Evolution API no banco do Billing, CR-008) |
| RN-059 | §2.2.1 a §2.2.4 (`entregaLiberada` calculado pelo Billing, sem coluna; prazo do adendo recomeça ao voltar a pendente, CR-005) |
| RN-051 | §0, §2.5, §3 |
| RN-011 | §2.4.1, §2.4.2 (reserva pendente no ledger do Supplies) |
| RN-004, RN-007, RN-009, RN-010, RN-014, RN-015, RN-027, RN-029, RN-046, RN-049, RN-050, RN-052 a RN-056 | sem tabela própria; ver `ARCHITECTURE.md`, `API_CONTRACTS.md` e `SECURITY.md` |
