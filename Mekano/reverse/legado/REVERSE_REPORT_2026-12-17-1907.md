# Reverse Engineering Report — Mekano (BC legado = Mekano-API)

> **Self-sufficiency:** partial — as regras completas, com todas as âncoras e trechos, estão em `reverse/legado/CANDIDATES.md` (65 candidatas, fila viva); este relatório resume e referencia. Dúvidas: `reverse/legado/UNKNOWNS.md`. Contagens: `reverse/legado/COVERAGE.md`.

## 1. Architecture Overview & Bounded Contexts
> **Human entry point:** a leitura humana fica na camada `reverse/guide/` (skill `gm-legacy-guide`); este relatório é substrato máquina-primeiro.

- **Resumo da rodada em linguagem de negócio:** o Mekano-API é o sistema único da oficina das fases 1 e 2: cadastra clientes, veículos, serviços e peças, abre a ordem de serviço (OS), deixa o mecânico diagnosticar, gera o orçamento automaticamente e espera o cliente aprovar (pelo link, pelo WhatsApp ou o orçamento vence em 72 horas). Aprovado o orçamento, as peças ficam reservadas no estoque e, se faltarem, um pedido de compra é aberto sozinho. Quando o serviço termina, a cobrança é gerada na hora; o pagamento é confirmado à mão por admin ou financeiro e é apenas simulado (não há cobrança real). O veículo só sai depois do pagamento, exceto OS cancelada, que pode ser devolvida. Tudo roda em um único serviço com um banco, e o cliente por CPF não consegue se autenticar neste código (isso ficou para uma função externa, não analisada). A infraestrutura (Terraform, Kubernetes, pipelines) também está no repositório e, neste ponto, está marcada para destruir o ambiente no próximo push em main.
- **Analysis mode:** `full` — não há relatório anterior nem hashes antigos; é a primeira rodada do produto.
- **Layout mode:** `staged` (gatilho: 62 endpoints > 60; 18 tabelas; 1 BC nesta rodada; projeção de relatório < 1.500 linhas). BC desta rodada: `legado`.
- **Reference commits (frozen source):** `Mekano-API @ 96d66e5` (main, árvore de trabalho limpa). Congelados pelo charter e **não analisados nesta rodada**: `Mekano-OS-Service-API @ b368afb` (develop), `Mekano-Billing-Service-API @ 0e34086`, `Mekano-Execution-Service-API @ 45230a7`, `Mekano-Registry-Service-API @ 2305a99`, `Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3`.
- **Δ Delta:** não aplicável (modo full).
- **Repositories analyzed:** `Mekano-API` (código Java, Flyway, Terraform, k8s, GitHub Actions). Fase 3 faltante (Lambda de autenticação CPF, infra K8s, infra de banco) fora do escopo (charter §9).
- **Detected stacks:** Java 17 + Quarkus (JAX-RS, CDI, Panache/Hibernate ORM, SmallRye JWT/Fault Tolerance/OpenAPI, Micrometer), PostgreSQL 16 + Flyway, arquitetura hexagonal em 4 módulos Maven (domain, application, infrastructure, rest) — [Mekano-API pom.xml:1 @96d66e5]; Terraform (AWS: VPC, EKS, RDS), Kubernetes (NGINX Ingress, HPA), GitHub Actions; Evolution API (WhatsApp) como dependência externa.
- **Hierarchical indexing (P-05):** não usado (≈291 arquivos Java de produção, abaixo de 500).
- **Code graph:** não utilizado nesta rodada — análise grep/glob-only.
- **Self-verification (CoVe):** executado — 9 perguntas checadas (candidata sem âncora com hash? nível de confiança coerente? endpoint listado existe na Resource citada? tabela/campo PII existe na migration? contagens de baseline batem com a mineração? todo U está no ledger e nenhuma candidata nasce de U? vocabulário coerente com o glossário do checkpoint? enum de status citado existe? endpoint público tem mesmo @PermitAll?); 14 correções de linha/caminho aplicadas na verificação mecânica (deslocamentos de 1 a 4 linhas e um caminho de filtro).
- **Unknowns:** 19 open / 0 resolved — ledger em `reverse/legado/UNKNOWNS.md` (seção 11).
- **Identified Bounded Contexts (eventos + vocabulário, P-07; pastas são só sinal auxiliar):**
  - **Atendimento / Ordem de Serviço** (núcleo): OS, ItemOs, Orçamento, cobrança, pagamento, entrega, auditoria da OS — agregados `OrdemDeServico`, `Orcamento`. Correspondência provável: OS-Service (+ Billing para cobrança/pagamento, Execution para execução).
  - **Cadastros**: `Cliente`, `Veiculo`, `Servico`. Correspondência: Registry-Service.
  - **Suprimentos / Estoque**: `Peca` (saldo, reservado, mínimo), `RequisicaoCompra`, `NfEntrada`. Correspondência: Supplies-Purchase-Request-Service.
  - **Identidade e Acesso**: `User`, `UserRole`, `RefreshToken`, JWT, rate limit, view de autenticação de cliente.
  - **Comunicação (WhatsApp / Evolution)**: observers de orçamento, pagamento, cancelamento; webhook de resposta.
  - **Entrega e Infraestrutura** (transversal): Terraform, k8s, CI/CD, métricas Micrometer.
- **Citations verified:** citations verified: 330/330 valid (arquivo existe, linha ≤ tamanho do arquivo e hash = HEAD congelado 96d66e5; em 184/184 âncoras da fila o trecho citado também foi conferido na linha real)

## 2. Data Model by Aggregates (DDD)
> Legenda PII: `⚠️ PII` = campo potencialmente sensível (LGPD) — sinalização para triagem, sem juízo. O charter registra "sem dados pessoais reais" (compliance ❌); a marcação é só triagem.
> Constraints `CHECK` aparecem na tabela. Fatia 6: 1 CHECK (`chk_servicos_valor`), 0 triggers, 0 procedures/functions, 1 view com lógica.
> **Completeness baseline (P-04):** tabelas detectadas nas migrations: 18 · cobertas: 18/18 (+1 view). Entidades JPA: 16/16. `servicos_executados` e `pecas_usadas` (V12, desenho original) não têm entidade JPA (ver U-LEG-018); `ordens_servico` (V18/V25) é duplicata simplificada com entidade própria.

### Aggregate: OrdemDeServico (raiz do contexto de Atendimento)
- **Main Table:** `ordens_de_servico` (PK `id`, `uuid` único, `@Version`) — [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/entity/OrdemDeServicoEntity.java:16 @96d66e5], [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/entity/OrdemDeServicoEntity.java:70 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V18__create_ordens_de_servico_table.sql:4 @96d66e5].
- **Child Tables / VOs:** `os_itens` (`os_uuid`, `referencia_uuid`, `tipo` PECA/SERVICO, `quantidade`; único por OS+referência+tipo) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V35__create_os_itens_table.sql:4 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V35__create_os_itens_table.sql:18 @96d66e5]; `os_audit_logs` (ação, `usuario_email` ⚠️ PII, observação, metadata JSON) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V26__create_os_audit_logs.sql:1 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V26__create_os_audit_logs.sql:6 @96d66e5]; `processed_events` (chave `tipo:uuid` única, idempotência) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V30__create_processed_events_table.sql:2 @96d66e5].
- **Notable Fields (domínio):** `status` StatusOS (RECEBIDA, EM_DIAGNOSTICO, AGUARDANDO_APROVACAO, AGUARDANDO_EXECUCAO, EM_EXECUCAO, FINALIZADA, ENTREGUE, CANCELADA), `statusPagamento` (NAO_COBRADO, AGUARDANDO_PAGAMENTO, CONFIRMADO, CANCELADO), `statusEntrega` (NAO_LIBERADA, LIBERADA_PARA_ENTREGA, ENTREGUE), `valorCobrado`, `referenciaPagamento`, `recebidoPor`, `mecanicoUuid`, `orcamentoUuid`, `motivoCancelamento`, datas de diagnóstico/execução/aprovação/cobrança/pagamento/entrega — [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/OrdemDeServico.java:44 @96d66e5], [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/OrdemDeServico.java:56 @96d66e5].

### Aggregate: Orcamento
- **Main Table:** `orcamentos` (`ordem_servico_uuid`, `status` PENDENTE/APROVADO/REPROVADO/EXPIRADO, `valor_total` NUMERIC(12,2), `data_expiracao`, `itens_json` TEXT) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V19__create_orcamentos_table.sql:4 @96d66e5], [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOrcamento.java:4 @96d66e5]. Os itens ficam serializados em JSON (sem tabela filha); cada item referencia peça ou serviço — [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/valueobject/ItemOrcamento.java:32 @96d66e5].

### Aggregate: Cliente e Veiculo (Cadastros)
- **Main Table:** `clientes` (`cpf` VARCHAR(11) único, soft delete) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V7__create_clientes_table.sql:5 @96d66e5]. Campos: `nome` ⚠️ PII, `cpf` ⚠️ PII [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V7__create_clientes_table.sql:10 @96d66e5], `email` ⚠️ PII [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V7__create_clientes_table.sql:11 @96d66e5], `telefone` ⚠️ PII [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V7__create_clientes_table.sql:12 @96d66e5], endereço (`logradouro`…`cep`) ⚠️ PII [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V7__create_clientes_table.sql:13 @96d66e5].
- **Veiculo:** `veiculos` (`cliente_uuid`, `placa` VARCHAR(7) único, marca, modelo, ano) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V8__create_veiculos_table.sql:5 @96d66e5]; `placa` marcada `? PII (possível, não verificado)` [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V8__create_veiculos_table.sql:9 @96d66e5].
- **View de integração:** `auth_customer_view` expõe `customer_id`, `cpf` ⚠️ PII, `display_name`, `status`, `roles=['cliente']` — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V40__create_auth_customer_view.sql:4 @96d66e5].

### Aggregate: Servico
- `servicos` (`nome` único entre ativos, `valor`; `CHECK (valor > 0)`) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V6__create_servicos_table.sql:7 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V6__create_servicos_table.sql:21 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V6__create_servicos_table.sql:27 @96d66e5].

### Aggregate: Peca (Suprimentos)
- `pecas` (`codigo`, `valor_unitario`, `saldo`, `saldo_reservado`, `estoque_minimo`) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V9__create_pecas_table.sql:4 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V34__add_saldo_reservado_to_pecas.sql:5 @96d66e5]. Observação: V9 declara `estoque_minimo INTEGER NOT NULL` enquanto o domínio trata o mínimo como opcional (null) — [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Peca.java:174 @96d66e5].

### Aggregate: RequisicaoCompra e NfEntrada
- `requisicoes_compra` + `itens_requisicao_compra` (peça + quantidade; coluna `peca_id` antiga removida) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V10__create_requisicoes_compra_table.sql:4 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V36__multi_item_requisicao_compra.sql:5 @96d66e5]. Status ABERTA, ENVIADA, COMPRA_APROVADA, PRODUTO_RECEBIDO, CANCELADA e motivo ESTOQUE_MINIMO/ORDEM_SERVICO — [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusRequisicao.java:12 @96d66e5].
- `nf_entradas` (chave de acesso 44 dígitos, `valor_total`, `requisicao_compra_id`) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V11__create_nf_entradas_table.sql:4 @96d66e5].

### Aggregate: User (Identidade)
- `users` (`email` único ⚠️ PII, `password_hash`, soft delete) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V1__create_users_table.sql:5 @96d66e5]; `user_roles` (único por usuário+perfil) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V13__create_user_roles.sql:1 @96d66e5], [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V13__create_user_roles.sql:13 @96d66e5]; `refresh_tokens` (jti único, hash SHA-256) — [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V2__create_refresh_tokens_table.sql:4 @96d66e5].

## 3. Mapped API Contracts
> **Completeness baseline (P-04):** endpoints detectados nas Resources: 62 · mapeados: 62/62. Prefixo global `/api/v1` — [Mekano-API mekano-rest/src/main/resources/api-config.yml:4 @96d66e5]. A âncora aponta a anotação HTTP do método; o perfil é o da classe ou do método.

| Método | Endpoint | Request DTO | Response DTO | Roles / Auth | Evidência |
|---|---|---|---|---|---|
| POST | `/auth/login` | `LoginRequest` | `TokenResponse` | público (rate limit 10/min) | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/infrastructure/rest/auth/AuthResource.java:22 @96d66e5] |
| POST | `/auth/refresh` | `RefreshRequest` | `TokenResponse` | público | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/infrastructure/rest/auth/AuthResource.java:32 @96d66e5] |
| POST | `/auth/logout` | `LogoutRequest` | — | público | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/infrastructure/rest/auth/AuthResource.java:40 @96d66e5] |
| POST | `/admin/usuarios` | `AdminCreateUserRequest` | `AdminCreateUserResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/AdminUserResource.java:32 @96d66e5] |
| GET | `/admin/usuarios` | — (paginação) | `AdminUserSummaryResponse[]` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/AdminUserResource.java:48 @96d66e5] |
| DELETE | `/admin/usuarios/{uuid}` | — | 204 | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/AdminUserResource.java:62 @96d66e5] |
| GET | `/alertas` | — | `AlertaResponse[]` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/AlertaResource.java:31 @96d66e5] |
| POST | `/clientes` | `CreateClienteRequest` | `ClienteResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ClienteResource.java:51 @96d66e5] |
| PUT | `/clientes/{id}` | `UpdateClienteRequest` | `ClienteResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ClienteResource.java:76 @96d66e5] |
| GET | `/clientes` | — | `ClientePageResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ClienteResource.java:93 @96d66e5] |
| GET | `/clientes/{id}` | — | `ClienteResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ClienteResource.java:121 @96d66e5] |
| DELETE | `/clientes/{id}` | — | 204 | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ClienteResource.java:134 @96d66e5] |
| PUT | `/clientes/{id}/ativar` | — | `ClienteResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ClienteResource.java:145 @96d66e5] |
| POST | `/veiculos` | `CreateVeiculoRequest` | `VeiculoResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/VeiculoResource.java:51 @96d66e5] |
| PUT | `/veiculos/{id}` | `UpdateVeiculoRequest` | `VeiculoResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/VeiculoResource.java:76 @96d66e5] |
| GET | `/veiculos` | — | `VeiculoPageResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/VeiculoResource.java:93 @96d66e5] |
| GET | `/veiculos/{id}` | — | `VeiculoResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/VeiculoResource.java:124 @96d66e5] |
| DELETE | `/veiculos/{id}` | — | 204 | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/VeiculoResource.java:137 @96d66e5] |
| PUT | `/veiculos/{id}/ativar` | — | `VeiculoResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/VeiculoResource.java:148 @96d66e5] |
| POST | `/servicos` | `CreateServicoRequest` | `ServicoResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ServicoResource.java:62 @96d66e5] |
| PUT | `/servicos/{id}` | `UpdateServicoRequest` | `ServicoResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ServicoResource.java:87 @96d66e5] |
| GET | `/servicos/{id}` | — | `ServicoResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ServicoResource.java:110 @96d66e5] |
| GET | `/servicos` | — | `ServicoPageResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ServicoResource.java:127 @96d66e5] |
| DELETE | `/servicos/{id}` | — | 204 | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ServicoResource.java:161 @96d66e5] |
| PUT | `/servicos/{id}/ativar` | — | `ServicoResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/ServicoResource.java:175 @96d66e5] |
| POST | `/pecas` | `CreatePecaRequest` | `PecaResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/PecaResource.java:52 @96d66e5] |
| GET | `/pecas/{id}` | — | `PecaResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/PecaResource.java:66 @96d66e5] |
| PUT | `/pecas/{id}` | `UpdatePecaRequest` | `PecaResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/PecaResource.java:78 @96d66e5] |
| DELETE | `/pecas/{id}` | — | 204 (409 se OS ativa) | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/PecaResource.java:93 @96d66e5] |
| PUT | `/pecas/{id}/ativar` | — | `PecaResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/PecaResource.java:104 @96d66e5] |
| GET | `/pecas` | — | `PecaPageResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/PecaResource.java:114 @96d66e5] |
| POST | `/requisicoes-compra` | `CreateRequisicaoCompraRequest` | `RequisicaoCompraResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:56 @96d66e5] |
| GET | `/requisicoes-compra/{id}` | — | `RequisicaoCompraResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:69 @96d66e5] |
| GET | `/requisicoes-compra` | — | `RequisicaoCompraPageResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:80 @96d66e5] |
| PUT | `/requisicoes-compra/{id}/cancelar` | — | `RequisicaoCompraResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:101 @96d66e5] |
| PUT | `/requisicoes-compra/{id}/enviar` | — | `RequisicaoCompraResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:114 @96d66e5] |
| PUT | `/requisicoes-compra/{id}/receber` | — | `RequisicaoCompraResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:127 @96d66e5] |
| POST | `/nf-entrada` | `CreateNfEntradaRequest` | `NfEntradaResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/NfEntradaResource.java:49 @96d66e5] |
| GET | `/nf-entrada/{id}` | — | `NfEntradaResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/NfEntradaResource.java:67 @96d66e5] |
| GET | `/nf-entrada` | — | `NfEntradaPageResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/NfEntradaResource.java:79 @96d66e5] |
| POST | `/os` | `CreateOrdemDeServicoRequest` | `OrdemDeServicoResponse` (201) | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:90 @96d66e5] |
| GET | `/os` | — (page,size,sort) | `OrdemDeServicoPageResponse` | admin, atendente, mecanico | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:108 @96d66e5] |
| GET | `/os/{id}/status` | — | `OrdemDeServicoStatusResponse` | **público** | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:125 @96d66e5] |
| GET | `/os/{id}` | — | `OrdemDeServicoResponse` | admin, atendente, mecanico | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:137 @96d66e5] |
| PUT | `/os/{id}` | `CreateOrdemDeServicoRequest` | `OrdemDeServicoResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:148 @96d66e5] |
| PUT | `/os/{id}/iniciar-diagnostico` | — | `OrdemDeServicoResponse` | mecanico, admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:165 @96d66e5] |
| PUT | `/os/{id}/finalizar-diagnostico` | `FinalizarDiagnosticoRequest` | `OrdemDeServicoResponse` | mecanico, admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:175 @96d66e5] |
| PUT | `/os/{id}/cancelar` | `{motivo}` | `OrdemDeServicoResponse` | admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:194 @96d66e5] |
| PATCH | `/os/{id}/entregar` | `RecebidoPorRequest` | `OrdemDeServicoResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:205 @96d66e5] |
| PATCH | `/os/{id}/confirmar-pagamento` | — | `PagamentoResponse` | admin, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:218 @96d66e5] |
| PUT | `/os/{id}/iniciar-execucao` | `IniciarExecucaoRequest` | `OrdemDeServicoResponse` | mecanico, admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:237 @96d66e5] |
| PUT | `/os/{id}/finalizar-execucao` | `FinalizarExecucaoRequest` | `OrdemDeServicoResponse` | mecanico, admin | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:250 @96d66e5] |
| GET | `/os/{id}/detalhamento` | — | `OrdemDeServicoDetailResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:263 @96d66e5] |
| GET | `/os/tempo-medio` | — (dataInicio, dataFim) | `TempoMedioResponse` | admin, atendente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:300 @96d66e5] |
| GET | `/os/filtro` | — (status, clienteId, veiculoId, datas) | `OrdemDeServicoPageResponse` | admin, atendente, mecanico | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:316 @96d66e5] |
| GET | `/os/{uuid}/audit` | — | `OsAuditLogResponse[]` | admin, atendente, mecanico, financeiro | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OsAuditResource.java:25 @96d66e5] |
| GET | `/orcamentos/os/{osUuid}` | — | `OrcamentoResponse` | admin, atendente, mecanico, cliente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrcamentoResource.java:43 @96d66e5] |
| GET | `/orcamentos` (query da OS) | — | `OrcamentoResponse` | admin, atendente, mecanico, cliente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrcamentoResource.java:55 @96d66e5] |
| GET | `/orcamentos/{uuid}` | — | `OrcamentoResponse` | admin, atendente, mecanico, cliente | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrcamentoResource.java:66 @96d66e5] |
| POST | `/orcamentos/{uuid}/aprovar` | — | `OrcamentoResponse` | **público** (idempotente) | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrcamentoResource.java:79 @96d66e5] |
| POST | `/orcamentos/{uuid}/reprovar` | `ReprovarMotivoRequest` | `OrcamentoResponse` | **público** (idempotente) | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrcamentoResource.java:94 @96d66e5] |
| POST | `/webhooks/evolution` | JSON da Evolution (`MESSAGES_UPSERT`) | 200 / 401 | público + token (fail-closed) | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/WebhookEvolutionResource.java:66 @96d66e5] |

Erros: `AppException` carrega o status HTTP (400/404/409/503...) e `DomainException` vira 422 — [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/exception/ApiExceptionMapper.java:48 @96d66e5], [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/exception/DomainExceptionMapper.java:29 @96d66e5]. Não há endpoint para marcar requisição como COMPRA_APROVADA (U-LEG-014) nem para pagamento via gateway (U-LEG-002).

## 4. Interface Structure (Frontend)
> **Completeness baseline (P-04):** telas/rotas de FE detectadas no repo: 0 · mapeadas: 0/0. O frontend está fora do escopo do charter e não existe neste repositório.
- **Screens / Routes:** nenhuma. Consumidores observados: coleção Postman/Newman rodada pelo CI — [Mekano-API .github/workflows/ci.yml:81 @96d66e5] —, o link de aprovação do orçamento e o WhatsApp do cliente (webhook).
- **Guards / Permissions:** apenas no backend (`@RolesAllowed`/`@PermitAll` por Resource, seção 3).
- **Evidência de configuração OpenAPI:** [Mekano-API mekano-rest/src/main/resources/openapi-config.yml:1 @96d66e5].

## 5. Security (Observed Posture)
> Só a postura observada (sem juízo de vulnerabilidade/compliance — análise formal fica com `gm-security-audit`).

| Aspecto | Implementação | Evidência |
|---|---|---|
| Autenticação de staff | e-mail+senha (BCrypt), JWT EdDSA 15 min, issuer `mekano-api`, `groups` = perfil; refresh 30 dias rotativo | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/auth/AuthService.java:46 @96d66e5] [Mekano-API mekano-rest/src/main/resources/auth-config.yml:6 @96d66e5] [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/auth/RefreshTokenService.java:23 @96d66e5] |
| Autenticação de cliente | não observada no monólito; a view `auth_customer_view` serve a um componente externo (Mekano-Serverless) | [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V40__create_auth_customer_view.sql:1 @96d66e5] |
| Multi-tenant | not observed in the analyzed scope | — |
| Lockout / bloqueio | sem lockout de conta; apenas rate limit por IP (10/min em /auth, 120/min no webhook) | [Mekano-API mekano-rest/src/main/resources/api-config.yml:35 @96d66e5] [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/filter/RateLimitFilter.java:40 @96d66e5] |
| CORS | origens `*`; métodos GET/POST/PUT/DELETE/PATCH/OPTIONS | [Mekano-API mekano-rest/src/main/resources/api-config.yml:9 @96d66e5] |
| Chaves JWT | chave privada em arquivo/segredo montado; chave pública em recurso/segredo; `publicKey.pem` commitada em resources | [Mekano-API mekano-rest/src/main/resources/auth-config.yml:13 @96d66e5] [Mekano-API k8s/deployment.yaml:105 @96d66e5] [Mekano-API .github/workflows/cd.yml:422 @96d66e5] |
| Webhooks (tokens) | endpoint público validado por token (header `x-webhook-token` ou `apikey` no corpo), comparação em tempo constante, fail-closed | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/WebhookEvolutionResource.java:130 @96d66e5] [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/WebhookEvolutionResource.java:135 @96d66e5] |
| Endpoints públicos de negócio | `GET /os/{id}/status`, `POST /orcamentos/{uuid}/aprovar` e `/reprovar` (UUID como chave de acesso) | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:128 @96d66e5] [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrcamentoResource.java:82 @96d66e5] |
| PII em logs/DTOs | telefone nunca logado completo (documentado no serviço de resposta WhatsApp); senha inicial de usuário devolvida uma vez na criação | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/whatsapp/WhatsAppOrcamentoRespostaService.java:31 @96d66e5] [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/admin/AdminUserService.java:44 @96d66e5] |
| Credenciais semeadas | migration cria admin padrão (e-mail fixo) | [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V32__seed_admin_user.sql:7 @96d66e5] |
| Auditoria técnica | `createdBy/updatedBy` por JPA listener (UUID do JWT, PUBLICO ou SISTEMA) | [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/audit/AuditoriaListener.java:26 @96d66e5] |
| Segredos de pipeline | JWT, DB, Evolution, GHCR via GitHub Secrets/vars; ambiente `production` para apply | [Mekano-API .github/workflows/cd.yml:232 @96d66e5] |

## 6. Cross-Repo Drift (API × Frontend)
> `No API × FE divergence detected in the analyzed scope.` (não há frontend no repositório). Para registro, divergências **internas** (documentação/anotação × comportamento), candidatas a PEND, não a RN:

| # | Contrato / Campo | Código faz | Documento/anotação diz | Tipo | Evidência (código) | Evidência (doc) |
|---|---|---|---|---|---|---|
| 1 | estados terminais da OS | CANCELADA→ENTREGUE permitido | "ENTREGUE e CANCELADA são terminais" e "7 status" | PEND candidate | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:33 @96d66e5] | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:12 @96d66e5] |
| 2 | `PUT /requisicoes-compra/{id}/receber` | muda para PRODUTO_RECEBIDO | descrição fala em "RECEBIDA/COMPRADA" | PEND candidate | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/requisicao/RequisicaoCompraService.java:99 @96d66e5] | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/RequisicaoCompraResource.java:130 @96d66e5] |
| 3 | `PUT /os/{id}/iniciar-execucao`, transição inválida | DomainException → 422 | anotação OpenAPI promete 400 | PEND candidate | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/exception/DomainExceptionMapper.java:29 @96d66e5] | [Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/OrdemDeServicoResource.java:244 @96d66e5] |
| 4 | cancelamento de OS | matriz não permite FINALIZADA→CANCELADA | javadoc: "qualquer estado não-terminal" | PEND candidate | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:30 @96d66e5] | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/OrdemDeServico.java:243 @96d66e5] |
| 5 | estoque mínimo da peça | domínio aceita mínimo nulo (sem alerta) | coluna `estoque_minimo` é NOT NULL | PEND candidate | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Peca.java:174 @96d66e5] | [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V9__create_pecas_table.sql:11 @96d66e5] |

## 7. Induced Business Rules (Evidence-Anchored)
> Confiança: **High** = validação/autorização/evento/handler executável (`confirmed`) · **Medium** = inferência de schema/contrato/fluxo (`inferred`) · **Low** = só nome/convenção (vira U, não candidata). **As 65 candidatas estão `pending` e nenhuma é RN.** Texto, trechos e todas as âncoras de cada uma: `reverse/legado/CANDIDATES.md`. A fatia 4 usou leitura direta das classes (sem consulta de grafo).

### Eventos de domínio e handlers (event storming simulado)
| Evento | Publicado por | Consumidores (fase) |
|---|---|---|
| OrdemDeServicoCriadaEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:124 @96d66e5] | nenhum |
| ClienteCriadoEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/cliente/ClienteService.java:45 @96d66e5] | nenhum |
| VeiculoCriadoEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/vehicle/VeiculoService.java:66 @96d66e5] | nenhum |
| DiagnosticoFinalizadoEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:268 @96d66e5] | gera o Orçamento [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/event/DiagnosticoFinalizadoObserver.java:24 @96d66e5] (síncrono, mesma tx); WhatsApp [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/observer/WhatsAppOrcamentoObserver.java:54 @96d66e5] (AFTER_SUCCESS) |
| OrcamentoAprovadoEvent (só se houver peças) | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/orcamento/OrcamentoService.java:105 @96d66e5] | reserva estoque / requisição de compra [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/observer/PecaOrcamentoObserver.java:30 @96d66e5] |
| OSFinalizadaEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:422 @96d66e5] | gera cobrança [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/listener/CobrancaEmitidaListener.java:37 @96d66e5] |
| CobrancaGeradaEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/listener/CobrancaEmitidaListener.java:51 @96d66e5] | nenhum |
| PagamentoConfirmadoEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/MockPaymentService.java:64 @96d66e5] | WhatsApp retirada [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/observer/WhatsAppPagamentoObserver.java:49 @96d66e5]; auditoria [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/listener/PagamentoConfirmadoListener.java:25 @96d66e5] |
| EntregaConfirmadaEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:354 @96d66e5] | auditoria [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/listener/OSEntregueListener.java:28 @96d66e5] |
| OSCanceladaEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:330 @96d66e5], [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/orcamento/OrcamentoService.java:157 @96d66e5] | WhatsApp [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/observer/WhatsAppCancelamentoObserver.java:49 @96d66e5] (o job de SLA não publica este evento — U-LEG-019) |
| EstoqueMinimoAtingidoEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/nfentrada/NfEntradaService.java:87 @96d66e5], [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/peca/PecaService.java:69 @96d66e5] | requisição de compra automática [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/observer/EstoqueMinimoObserver.java:24 @96d66e5] |
| OsTransitionedEvent | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/os/OsAuditEventPublisher.java:26 @96d66e5] | trilha de auditoria [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/audit/OsAuditLogObserver.java:24 @96d66e5] |
| Declarados e nunca publicados | OSEntregueEvent, UserCreatedEvent, CobrancaEmitidaEvent | — |

### Candidatas por tema (IDs → CANDIDATES.md)
- **Ciclo da OS e estados (High):** CAND-LEG-001 a 008 — criação, validações, matriz de 8 estados, CANCELADA→ENTREGUE, só RECEBIDA edita, diagnóstico. *Âncora-chave:* [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:25 @96d66e5].
- **Orçamento (High):** CAND-LEG-009 a 018 — itens, geração via evento, SLA 72h, idempotência, aprovação/reprovação públicas. *Âncora-chave:* [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Orcamento.java:23 @96d66e5].
- **SLA e cancelamento (High):** CAND-LEG-019 e 020 — job de 12h e cancelamento (admin, libera reservas).
- **Execução, cobrança, pagamento, entrega (High):** CAND-LEG-021 a 028 — baixa de reserva no início da execução, cobrança automática, pagamento simulado e manual, regras de entrega. *Âncora-chave:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/MockPaymentService.java:60 @96d66e5].
- **Consulta e transparência (High):** CAND-LEG-029 a 031 — status público, liberado para execução, auditoria.
- **Comunicação (High):** CAND-LEG-032 a 035 — WhatsApp, webhook fail-closed, rate limit.
- **Estoque e suprimentos (High/Medium):** CAND-LEG-036 a 047 — saldo/reservado/disponível, reserva sem guarda, requisição automática, NF de entrada credita estoque. *Âncora-chave:* [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/repository/PecaRepositoryImpl.java:163 @96d66e5].
- **Cadastros (High):** CAND-LEG-048 a 052 — CPF, telefone, e-mail, placa, bloqueios de exclusão.
- **Identidade e perfis (High):** CAND-LEG-053 a 060 — 6 perfis, login e-mail/senha, JWT, refresh, view para CPF, admin seed, auditoria, idempotência.
- **Entrega/infra (High/Medium):** CAND-LEG-061 a 065 — CD, CI, k8s, Terraform, Flyway/seed.
- **NOT a candidate (viraram U):** nomes/comentários sem corpo executável que os confirme — `almoxarife` sem endpoint (U-LEG-009), `COMPRA_APROVADA` sem caminho (U-LEG-014), adendos ausentes (U-LEG-015), mensagens de CNPJ do fornecedor sem uso (U-LEG-004).

## 8. Open Questions and Points of Attention (PEND Candidates)
> `(blocking)` = bloqueia reimplementação/migração; `(cosmetic)` = cosmético; sem marca = severidade a triar.
- **PEND-LEG-001 (candidate, blocking):** pagamento é simulado no legado; qual é a regra de pagamento vigente (gateway real, quem confirma, idempotência)? *Evidência:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/MockPaymentService.java:53 @96d66e5] (U-LEG-002).
- **PEND-LEG-002 (candidate, blocking):** autenticação do cliente por CPF e emissão do JWT estão fora do monólito; contrato (issuer, algoritmo, claims, TTL) e quem o valida? *Evidência:* [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V40__create_auth_customer_view.sql:4 @96d66e5] (U-LEG-003).
- **PEND-LEG-003 (candidate, blocking):** regra de estados da OS: CANCELADA→ENTREGUE é desejado? FINALIZADA pode ser cancelada? *Evidência:* [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:33 @96d66e5] (U-LEG-001).
- **PEND-LEG-004 (candidate):** quem baixa saldo fora da execução e quando o mínimo é reavaliado (só após NF)? *Evidência:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/peca/PecaService.java:62 @96d66e5] (U-LEG-005).
- **PEND-LEG-005 (candidate):** veículo deve pertencer ao cliente da OS? *Evidência:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:99 @96d66e5] (U-LEG-006).
- **PEND-LEG-006 (candidate):** autor das ações de OS não é registrado na auditoria. *Evidência:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:125 @96d66e5] (U-LEG-007).
- **PEND-LEG-007 (candidate):** exclusão de peça/cliente não considera OS em AGUARDANDO_EXECUCAO. *Evidência:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/peca/PecaService.java:111 @96d66e5] (U-LEG-008).
- **PEND-LEG-008 (candidate):** perfil almoxarife sem permissões. *Evidência:* [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Role.java:7 @96d66e5] (U-LEG-009).
- **PEND-LEG-009 (candidate, blocking):** seed/demo e admin padrão em produção; `repair-at-start`. *Evidência:* [Mekano-API mekano-rest/src/main/resources/datasource-config.yml:20 @96d66e5] (U-LEG-011).
- **PEND-LEG-010 (candidate, blocking):** `.infra-action = destroy`. *Evidência:* [Mekano-API terraform/.infra-action:1 @96d66e5] (U-LEG-012).
- **PEND-LEG-011 (candidate):** falha na cobrança automática reverte a finalização (sem saga). *Evidência:* [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/listener/CobrancaEmitidaListener.java:36 @96d66e5] (U-LEG-016).
- **PEND-LEG-012 (candidate):** adendos de orçamento e CNPJ do charter não existem no legado. *Evidência:* [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/event/DiagnosticoFinalizadoObserver.java:28 @96d66e5] (U-LEG-015, U-LEG-017).
- **PEND-LEG-013 (candidate, cosmetic):** SLA vencido cancela a OS sem avisar o cliente (WhatsApp só no cancelamento manual/reprovação). *Evidência:* [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/job/SlaExpiryJob.java:50 @96d66e5] (U-LEG-019).

## 9. Round Candidate Queue — persisted in reverse/legado/CANDIDATES.md
> Estado: 65 candidatas `pending` (63 `confirmed`, 2 `inferred`), 0 graduadas, 0 rejeitadas. Sem owner/data de decisão até graduação humana (P-12).

| # | Candidata | Status | Strength | Owner | Date | Evidence |
|---|---|---|---|---|---|---|
| 1–65 | CAND-LEG-001 … CAND-LEG-065 | pending | 63 confirmed / 2 inferred | — | 2026-12-17 | ver CANDIDATES.md (ex.: [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:25 @96d66e5]) |

## 10. Round Coverage — persisted in reverse/legado/COVERAGE.md
| Slice | Count definition | Detected | Covered | Date | Reference hashes |
|---|---|---|---|---|---|
| 2. Model | tabelas mapeadas / tabelas em migrations | 18 | 18 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 3. Endpoints | endpoints mapeados / expostos | 62 | 62 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 4. Eventos | tipos de evento mapeados / declarados | 15 | 15 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — triggers | mapeados / detectados | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — SPs/funções | mapeadas / detectadas | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. DB — CHECK | mapeados / detectados | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. Jobs agendados | mapeados / detectados | 1 | 1 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. Tabelas de configuração | mapeadas / detectadas por nome | 0 | 0 | 2026-12-17 | Mekano-API @ 96d66e5 |
| 6. Proxy imperativo | métodos de escrita com ≥1 candidata / total listado | 46 | 30/46 | 2026-12-17 | Mekano-API @ 96d66e5 |
| Round — density | traceability_density: 184 âncoras verificadas ÷ 65 candidatas | 184 | 2,83 | 2026-12-17 | Mekano-API @ 96d66e5 |

**Imperative coverage pending triage (16 métodos públicos de escrita sem candidata — lacuna para triagem, não regra):** `PecaService.updatePeca`, `PecaService.debitarSaldo` (sem chamador de produção), `PecaService.creditarSaldo`, `PecaService.reservarSaldo`, `PecaService.debitarSaldoReservado`, `PecaService.liberarReserva`, `PecaService.reativar`, `ClienteService.updateCliente` (valida nome, e-mail e endereço obrigatórios), `ClienteService.reactivate`, `VeiculoService.update`, `VeiculoService.delete`, `VeiculoService.reactivate`, `ServicoService.update`, `ServicoService.delete`, `ServicoService.reactivate`, `RequisicaoCompraService.marcarComoComprada` (sem endpoint). Âncora de referência: [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/peca/PecaService.java:47 @96d66e5].

## 11. Residual Unknowns of the Round — persisted in reverse/legado/UNKNOWNS.md
> 19 U abertas (U-LEG-001 a U-LEG-019); texto completo e âncoras no ledger. Nenhuma resolvida: a auditoria de residuais releu o código para cada uma, e as que dependem de repositórios fora de escopo (Lambda, infra K8s/banco, microsserviços) permaneceram `open`. Próximas sondas (resume): U-LEG-003, U-LEG-012, U-LEG-013 (fase 3 e infra); U-LEG-002 e U-LEG-014 (comparar com Billing e Supplies).

| U-NNN | Open question (U) | Status | Owner | Date | Resolution / Evidence |
|---|---|---|---|---|---|
| U-LEG-001 | CANCELADA terminal? 7 vs 8 estados; FINALIZADA→CANCELADA? | open | — | 2026-12-17 | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/StatusOS.java:33 @96d66e5] |
| U-LEG-002 | Pagamento mock é o final ou existe Mercado Pago fora do repo? | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/MockPaymentService.java:53 @96d66e5] |
| U-LEG-003 | Contrato de auth por CPF/JWT do cliente (Lambda fora de escopo) | open | — | 2026-12-17 | [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V40__create_auth_customer_view.sql:1 @96d66e5] |
| U-LEG-004 | Existe emissão de NF de saída? | open | — | 2026-12-17 | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/NfEntrada.java:74 @96d66e5] |
| U-LEG-005 | Baixa de saldo fora da execução / reavaliação do mínimo | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/peca/PecaService.java:62 @96d66e5] |
| U-LEG-006 | Veículo precisa pertencer ao cliente da OS? | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:99 @96d66e5] |
| U-LEG-007 | Autor da ação na auditoria da OS | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:125 @96d66e5] |
| U-LEG-008 | Exclusão de peça/cliente com OS em AGUARDANDO_EXECUCAO | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/peca/PecaService.java:111 @96d66e5] |
| U-LEG-009 | Perfil almoxarife sem uso | open | — | 2026-12-17 | [Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Role.java:7 @96d66e5] |
| U-LEG-010 | Texto da notificação de cancelamento (reuso da mensagem de retirada) | open | — | 2026-12-17 | [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/observer/WhatsAppCancelamentoObserver.java:65 @96d66e5] |
| U-LEG-011 | Seed/demo e repair do Flyway em prod; versões V21/V22/V28 ausentes | open | — | 2026-12-17 | [Mekano-API mekano-rest/src/main/resources/datasource-config.yml:20 @96d66e5] |
| U-LEG-012 | `.infra-action = destroy` é intencional? | open | — | 2026-12-17 | [Mekano-API terraform/.infra-action:1 @96d66e5] |
| U-LEG-013 | Onde vivem infra K8s/banco (cabeçalho do CD × Terraform local) | open | — | 2026-12-17 | [Mekano-API .github/workflows/cd.yml:4 @96d66e5] |
| U-LEG-014 | COMPRA_APROVADA alcançável? | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/requisicao/RequisicaoCompraService.java:71 @96d66e5] |
| U-LEG-015 | Adendos de orçamento previstos no charter | open | — | 2026-12-17 | [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/event/DiagnosticoFinalizadoObserver.java:28 @96d66e5] |
| U-LEG-016 | Falha na cobrança automática (sem saga) | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/listener/CobrancaEmitidaListener.java:36 @96d66e5] |
| U-LEG-017 | CNPJ de cliente (charter) × só CPF | open | — | 2026-12-17 | [Mekano-API mekano-infrastructure/src/main/resources/db/migration/V7__create_clientes_table.sql:10 @96d66e5] |
| U-LEG-018 | Eventos sem consumidor / nunca publicados; tabelas V12 sem entidade | open | — | 2026-12-17 | [Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/ordemdeservico/OrdemDeServicoService.java:124 @96d66e5] |
| U-LEG-019 | Cancelamento por SLA não notifica o cliente | open | — | 2026-12-17 | [Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/job/SlaExpiryJob.java:50 @96d66e5] |

## Apêndice A — Pontos de paridade para comparar com os microsserviços (rodadas futuras)
1. **Regras de OS/status:** 8 estados e matriz (CAND-LEG-004/CAND-LEG-005); orçamento antes da execução; SLA de 72h com cancelamento automático (CAND-LEG-012/CAND-LEG-019); só RECEBIDA edita (CAND-LEG-007); CANCELADA→ENTREGUE (devolução).
2. **Pagamento/cobrança:** cobrança automática ao finalizar execução, valor = total do orçamento (CAND-LEG-022/CAND-LEG-023); pagamento simulado e confirmado manualmente (CAND-LEG-025/CAND-LEG-026), a comparar com o Billing (Mercado Pago, webhook, saga); entrega só após pagamento (CAND-LEG-027); idempotência por `processed_events` (CAND-LEG-060).
3. **Estoque/suprimentos:** saldo, reservado, disponível; reserva ao aprovar o orçamento, baixa ao iniciar execução, liberação ao cancelar/expirar (CAND-LEG-021/CAND-LEG-038/CAND-LEG-039); requisição automática (ORDEM_SERVICO e ESTOQUE_MINIMO); crédito de estoque só na NF de entrada (CAND-LEG-044/CAND-LEG-045).
4. **Auth CPF/JWT:** o legado só tem login e-mail/senha (JWT EdDSA 15 min) e a view `auth_customer_view` para a Lambda (CAND-LEG-054/CAND-LEG-056); o JWT de cliente por CPF deve ser comparado com Registry/OS e com a Lambda da fase 3.
5. **Cadastros:** CPF com dígito verificador e único; sem CNPJ; placa Mercosul/antiga única; serviço com valor > 0 (CAND-LEG-048 a 052).
6. **Execução:** início exige mecânico e debita reserva; não há fila de execução no monólito (comparar com Execution-Service).
7. **Comunicação:** WhatsApp por Evolution API (orçamento, retirada/cancelamento, resposta sim/não) (CAND-LEG-032/CAND-LEG-033); não consta no escopo dos microsserviços do charter.
8. **Consistência:** o monólito usa transação única e eventos CDI síncronos (sem saga/compensação); falha de cobrança reverte a finalização (U-LEG-016).
