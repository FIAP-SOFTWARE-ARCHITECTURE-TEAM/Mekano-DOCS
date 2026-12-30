# API Contracts — Mekano

> **Derived from:** DATA_MODEL.md, REQUIREMENTS.md (RN-001 a RN-064), CR-001, CR-002, CR-003, CR-004, CR-005, CR-006, CR-007, CR-008, DECISIONS.md (ADR-004, ADR-006, ADR-010, ADR-012, ADR-016, ADR-017, ADR-018, ADR-019, ADR-020, ADR-021; a ADR-015 foi substituída pela ADR-016 e a ADR-001 pela ADR-017), `reverse/<BC>/REVERSE_REPORT_*` §3, §12, §14 e `reverse/DIVERGENCIAS_CONSOLIDADO.md`.
> **Last updated:** 20/12/2026 (CR-008)

O produto expõe **apenas APIs** (ADR-006, sem front-end), em 5 serviços REST e um barramento de eventos. Este documento descreve o **contrato alvo**. A coluna **Estado** diz como o código no HEAD congelado se compara: `existente`, `alterado`, `novo`, `remover`. Nomes de eventos, filas e rotas marcados **proposto** são escolha desta tradução e ainda não foram confirmados pelo operador. As decisões da CR-002, da CR-003, da CR-004, da CR-005, da CR-006, da CR-007 e da CR-008 estão em `ARCHITECTURE.md` §9.1.

## General Conventions

### Serviços e base URL

| Serviço | Repositório | Base path | Observação |
|---|---|---|---|
| OS | `Mekano-OS-Service-API` | `/api/v1` | Ingress expõe `/api/os` reescrito para `/api/v1/os` |
| Billing | `Mekano-Billing-Service-API` | `/api/v4` | Porta 8083 |
| Execution | `Mekano-Execution-Service-API` | `/api/v1` | `/execucoes/**` e `/fila/**` |
| Registry | `Mekano-Registry-Service-API` | `/api/v4` | Rotas internas em `/api/v4/internal/**` |
| Supplies | `Mekano-Supplies-Purchase-Request-Service-API` | `/api/v4` | Porta 8082; rotas internas em `/api/v4/internal/**` |

Cada serviço publica `/q/health`, `/q/metrics` (Prometheus, RN-056), `/q/openapi` e `/q/swagger-ui`. O prefixo de versão diverge entre serviços (`v1` e `v4`) por herança do código; a unificação não é exigida por nenhum RN.

### Autenticação (RN-046)

Todo endpoint exige `Authorization: Bearer <JWT>` com o perfil correto (matriz em `SECURITY.md`). Chamadas entre serviços usam **token de serviço** (perfil `service:<nome>`; o perfil vai no claim `groups`, como no token de cliente; o serviço obtém o token com identificador e segredo, §10.2). Exceções documentadas: `/q/health/**` e o webhook do Mercado Pago, que se protege por assinatura (RN-027). **`GET /os/{id}/status` deixa de ser público e exige login** (CR-002). **Hoje nenhum endpoint dos 5 serviços aplica autenticação** (D-26, C-12). Os tokens (equipe, cliente e serviço) são **emitidos pela função de login do Mekano-Serverless**, que está no escopo (ADR-017, RN-062, RN-063; contrato em §10); os serviços **só validam**. O perfil do cliente é o valor `cliente` em `groups` (não há perfil `CLIENTE` nem claim `clienteUuid`). O administrador herda os perfis de mecânico, recepção e almoxarife; o perfil `financeiro` não existe mais (`SECURITY.md`).

### Formato de datas

| Contexto | Formato |
|---|---|
| Datas de negócio (filtros `dataInicio`, `dataFim`) | `YYYY-MM-DD` |
| Timestamps (`criadoEm`, `occurredAt`, `expiraEm`...) | `YYYY-MM-DDTHH:mm:ssZ` (UTC) |

### Envelope de listagem paginada

Listagens usam paginação por **offset**, como o código já faz: `page` (padrão 0) e `size` (padrão 20, máximo 100) e `sort` onde existir. Recursos únicos são devolvidos diretamente, sem envelope.

```json
{ "content": [], "page": 0, "size": 20, "totalElements": 0, "totalPages": 0 }
```

Listas pequenas e estáticas (`/mercado-pago/pedidos?ordemServicoUuid=`) devolvem array direto.

### Envelope de erro

Os 5 serviços usam `application/problem+json` (RFC 9457). O catálogo está em `ERROR_CATALOG.md`.

```json
{ "type": "about:blank", "title": "Conflito de estado", "status": 409, "detail": "OS Finalizada não pode ser cancelada.", "instance": "/api/v1/os/{id}/cancelar" }
```

Erros de validação (400) acrescentam a lista `errors: [{ "field": "...", "message": "..." }]`.

### Códigos HTTP (ADR-004)

| Código | Situação |
|---|---|
| 200, 201, 202, 204 | Leitura, criação, aceite assíncrono (finalizar, reprocessar), exclusão e reativação |
| 400 | Dado de entrada inválido (Bean Validation, limite de 100 itens, CPF com dígitos inválidos, telefone do cliente ausente ou fora do formato de 10 ou 11 dígitos) |
| 401, 403 | Sem token ou token inválido; perfil sem permissão |
| 404 | Recurso inexistente |
| **409** | **Toda ação recusada porque o recurso está em estado que não a permite** (transição inválida, exclusão com OS pendente, estoque insuficiente, duplicidade de NF ativa), nos 6 serviços |
| 422 | Dados válidos que violam regra de negócio que **não** depende do estado do recurso (ex.: veículo de outro cliente) |
| 502, 503 | Falha do Mercado Pago; serviço dependente indisponível |

O código atual devolve 422 para transições inválidas na OS, no Execution e no Billing (D-01, ADR-004); todos devem migrar para 409.

### Idempotência e correlação

- Comandos que criam efeito externo aceitam chave de idempotência (movimentos de estoque: `idempotencyKey`; pedido de pagamento: `idempotency_key` próprio).
- Todo serviço lê e devolve o cabeçalho `X-Correlation-Id` e o registra nos logs JSON (RN-056, ADR-011). Hoje só o legado o implementa.

---

## 1. OS-Service (`/api/v1`)

Fonte: OS §3 @b368afb.

| # | Método e caminho | RN | Códigos | Estado |
|---|---|---|---|---|
| 1.1 | `POST /os` `{clienteUuid, veiculoUuid, descricaoProblema, itens[]}` | RN-005, RN-006 | 201 + Location, 400, 404 (cliente, veículo ou item inexistente ou inativo), 422 (veículo não pertence ao cliente), **503** (Registry ou login indisponível, ERR-078) | existente |
| 1.2 | `GET /os?page&size&sort` | RN-013 | 200 | existente |
| 1.3 | `GET /os/filtro?status&clienteId&veiculoId&dataInicio&dataFim&page&size` | RN-013 | 200; ordem: Em execução, **Aguardando execução**, Aguardando aprovação, Em diagnóstico, Recebida, e a mais antiga primeiro (a prioridade manual existe só no Execution, §3.7); exclui Finalizada e Entregue | existente (ordem a conferir; lista sem total hoje) |
| 1.4 | `GET /os/tempo-medio?dataInicio&dataFim` | RN-057 | 200 `{tempoMedio, porMecanico[]}`; inclui o tempo pausado | existente |
| 1.5 | `GET /os/{id}/status` | RN-046 | 200 `{uuid, status, criadoEm, atualizadoEm}` (timestamps UTC com `Z`), **401 sem token**, **403** (cliente consultando OS de outro). **Hoje público**; alvo (CR-002): exige login. **Cliente consulta só a própria OS (403 se a OS é de outro cliente; código proposto)**; a equipe (recepção, mecânico, **almoxarife**, administrador) consulta qualquer OS (CR-003, RN-046; o almoxarife foi confirmado na CR-004, `ARCHITECTURE.md` §9.1 item 27); Execution usa token de serviço | alterado |
| 1.6 | `GET /os/{id}` | — | 200, 404 | existente |
| 1.7 | `GET /os/{id}/detalhamento` | RN-012 | 200: OS + itens + `orcamentoUuid` + `statusEntrega` + histórico de status (RN-006). Campos de orçamento chegam pelo evento `OrcamentoGerado` (a OS não chama o Billing) | novo (previsto e ausente, D-29) |
| 1.8 | `PUT /os/{id}` (dados da OS) | — | 200, 409 (só na OS `RECEBIDA`), **503** (Registry ou login indisponível, ERR-078) | existente |
| 1.9 | `PUT /os/{id}/iniciar-diagnostico` | — | 200, 404, 409 | existente |
| 1.10 | `PUT /os/{id}/finalizar-diagnostico` `{descricao, itens[]}` | RN-016 | 200, 400, 409, **503** (só com itens, ERR-078); publica `DiagnosticoFinalizado` | existente |
| 1.11 | `PUT /os/{id}/iniciar-execucao` `{mecanicoUuid, observacao}` | — | 200, 409 | existente |
| 1.12 | `PUT /os/{id}/finalizar-execucao` | RN-007 | **Removido**: a finalização só ocorre ao consumir `ExecucaoFinalizada`. O mecânico não finaliza direto na OS | remover |
| 1.13 | `PUT /os/{id}/cancelar` `{motivo}` | RN-001, RN-002, RN-004, RN-009 | 200, 400 (motivo vazio), 404, **409** se a OS já está Finalizada (RN-002), Entregue ou Cancelada. Aceita `EM_EXECUCAO` (RN-001). Cliente não cancela. Publica `OSCancelada` | alterado (hoje `EM_EXECUCAO` é recusada com 422, D-01) |
| 1.14 | `PATCH /os/{id}/entregar` `{recebidoPor}` | RN-003, RN-026, RN-059 | 200, 400, **409** se a OS **não está `CANCELADA`** e `statusEntrega` é `NAO_LIBERADA` (aguardando pagamento, pagamento estornado, ou adendo aprovado ainda não pago); **a OS `CANCELADA` vai a `ENTREGUE` mesmo com `NAO_LIBERADA`, sem 409** (RN-003, CR-005: o cliente pode ter recusado o orçamento e o veículo deve ser devolvido a ele), mas 409 se a OS está em qualquer outro status que não permita a entrega. A entrega só é liberada com o **orçamento original e todos os adendos aprovados pagos** (RN-059, CR-003); quem decide é o Billing, que informa `entregaLiberada` (nome proposto) no `PagamentoConfirmado`, e a OS **só aplica** o valor (CR-004, §6.3). Aceita OS `CANCELADA` e leva a `ENTREGUE` (RN-003), sem exigir liberação de pagamento. Publica `OSEntregue` | alterado (D-02) |
| 1.15 | `GET /internal/os/nao-encerradas?clienteUuid=&pecaUuid=` | RN-031 | 200 `{existe: boolean, total: int}`; "não encerrada" é toda OS fora de `ENTREGUE` e `CANCELADA`. Exige token de serviço do Registry. A consulta por `pecaUuid` usa o índice sobre `os_itens.REFERENCIA_UUID` (decisão técnica da RN-031, CR-005; `DATA_MODEL.md` §2.1.2). **Nome e forma propostos** | novo |

Corpo de `POST /os` (campos de item: `referenciaUuid` e `tipo` obrigatórios, `quantidade > 0`):

```json
{ "clienteUuid": "uuid", "veiculoUuid": "uuid", "descricaoProblema": "texto não vazio (máx. 500)",
  "itens": [ { "referenciaUuid": "uuid", "tipo": "PECA|SERVICO", "quantidade": 1 } ] }
```

Resposta `OrdemDeServicoResponse`: `uuid`, `clienteUuid`, `veiculoUuid`, `status`, `statusEntrega`, `descricaoProblema`, `motivoCancelamento`, `orcamentoUuid`, `mecanicoUuid`, `itens[{referenciaUuid, tipo, descricao, valorUnitario, quantidade}]`, carimbos `criadoEm`, `atualizadoEm`, `execucaoIniciadaEm`, `execucaoFinalizadaEm`, `entregueEm`, `recebidoPor`.

Efeitos de comando que cruzam serviços (sem chamada direta, RN-049): cancelar e finalizar **só publicam eventos**; a OS não chama consumo nem liberação de estoque (RN-036).

## 2. Billing-Service (`/api/v4`)

Fonte: Billing §3 @0e34086.

| # | Método e caminho | RN | Códigos | Estado |
|---|---|---|---|---|
| 2.1 | `POST /orcamentos` `{descricao, itens[{descricao, quantidade, valorUnitario}], ordemServicoUuid?}` | RN-016, RN-018, RN-021 | 201, 400 (`valorUnitario <= 0`), 404 (OS inexistente), 409 (OS já tem orçamento vigente). Fluxo normal é por evento `DiagnosticoFinalizado`; a rota manual permanece | alterado |
| 2.2 | `GET /orcamentos/{uuid}` | — | 200, 404 | existente |
| 2.3 | `POST /orcamentos/{uuid}/aprovar` | RN-017, RN-029 | 200, 404, **409** se não está `PENDENTE` (inclui `CANCELADO`, orçamento substituído por recusa de reserva, CR-004) ou venceu (hoje 422, ADR-004). Publica `OrcamentoAprovado` | alterado |
| 2.4 | `POST /orcamentos/{uuid}/reprovar` `{motivo?}` | RN-019, RN-029 | 200, 404, **409**. `motivo` opcional (hoje não existe corpo, D-08). Publica `OrcamentoReprovado` com o motivo | alterado |
| 2.5 | `POST /orcamentos/{uuid}/adendos` `{descricao, itens[]}` (rota **proposta**) | RN-020, RN-059, RN-021 | 201, 400, 404, 409 (orçamento original não aprovado), 403 (perfil). **O Billing emite o adendo a pedido do mecânico** (a chamada é do mecânico; o administrador herda). Cada item leva `{referenciaUuid, tipo (PECA/SERVICO), descricao, quantidade, valorUnitario}`; `referenciaUuid` e `tipo` são **obrigatórios** (400 se faltarem) e saem no `OrcamentoGerado`, porque a OS precisa deles para incluir os itens no escopo (RN-020). Cria orçamento `TIPO = ADENDO` só com os **itens novos**, prazo de **72 h contadas da emissão** (o prazo **recomeça** se o adendo voltar a pendente por recusa de reserva, RN-043, CR-005), e publica `OrcamentoGerado` com `tipo = ADENDO`. Aprovado, a cobrança é o **valor do adendo** (RN-059) | novo |
| 2.6 | `POST /pagamentos` `{orcamentoUuid}`; `GET /pagamentos/{uuid}`; `POST /pagamentos/{uuid}/confirmar` `{referenciaExterna}` | RN-022, RN-023, RN-046 | 201/200, 404, 409 (orçamento não aprovado ou pagamento duplicado, que é estornado: RN-023). `confirmar` (pagamento manual) é operado pela **recepção** (perfil `financeiro` removido) | existente |
| 2.7 | `POST /mercado-pago/pedidos` `{orcamentoUuid?, ordemServicoUuid?}`; `GET /mercado-pago/pedidos/{uuid}`; `GET /mercado-pago/pedidos?ordemServicoUuid=`; `GET .../{uuid}/qrcode.png?size=` | RN-022, RN-025 | 201 novo, 200 existente, 404, 409. Novo pedido permitido quando o anterior expirou ou foi cancelado (RN-025) | existente |
| 2.8 | `POST /mercado-pago/pedidos/{uuid}/sincronizar`, `/tentar-novamente`, `/cancelar` | RN-024, RN-025, RN-046 | 200, 404, 409 (estado não permite), 502 (Mercado Pago). Operados pela recepção (pagamento manual) | existente |
| 2.9 | `POST /mercado-pago/pedidos/{uuid}/simular-pagamento` | RN-015 | 200; **403** fora de dev/teste local (a simulação fica desligada na demonstração e em produção) | existente (guarda de ambiente a verificar) |
| 2.10 | `POST /mercado-pago/webhooks` (corpo livre `data.id` ou `id`; cabeçalhos `x-signature`, `x-request-id`) | RN-027, RN-022, RN-023 | 200 `{"status":"ok"}`; **401 sem assinatura válida** (hoje a verificação é opcional se faltar segredo ou cabeçalho, D-12). Pagamento `approved` publica `PagamentoConfirmado` (com `entregaLiberada`, §6.3); "em análise" não libera a OS | alterado |
| 2.11 | `GET /mercado-pago/pos`, `/lojas`, `/configuracao` | — | 200, 502 | existente |

Efeitos assíncronos alvo: consumir `DiagnosticoFinalizado` e criar o orçamento (RN-016); **enviar os avisos por WhatsApp (Evolution API)** disparados pelos próprios eventos do Billing (§6.6, RN-028, RN-061); job periódico (o legado rodava a cada 12 h; a periodicidade é decisão técnica) que expira orçamentos `PENDENTE` com `EXPIRA_EM` vencido, emitindo `OrcamentoExpirado` (RN-017); consumir `OSFinalizada` e gerar a cobrança automática (o pagamento ocorre **depois da finalização**, RN-014, RN-022); se a cobrança falhar, publicar `CobrancaFalhou` (§6.3); consumir `OSCancelada` e cancelar pedidos pendentes ou estornar o pago (RN-004, RN-029); **consumir `RefazerOrcamentoSolicitado` (nome proposto, CR-004, RN-043)**: no orçamento inicial, cancela o orçamento aprovado (`CANCELADO`) e gera um novo com os mesmos itens (`PENDENTE`, **prazo de 72 h recomeça**), publicando `OrcamentoGerado` (não publica `OrcamentoReprovado` nem `OrcamentoExpirado`, para a OS não ser cancelada); no adendo, devolve o adendo de `APROVADO` a `PENDENTE`, **recalcula `EXPIRA_EM` como o instante da volta + 72 h** (o prazo recomeça, RN-043, RN-059, CR-005) e cancela o pagamento dele ainda não pago. **O orçamento `CANCELADO` e substituído não gera evento próprio para a OS** (RN-018, CR-005): o único evento é o `OrcamentoGerado` do novo orçamento; a OS não é cancelada.

## 3. Execution-Service (`/api/v1`)

Fonte: Execution §3 @45230a7. Estado dos 17 endpoints: todos existentes, sem autenticação.

| # | Método e caminho | RN | Códigos e observação |
|---|---|---|---|
| 3.1 | `GET /execucoes?status&fase&mecanicoUuid&page&size`, `GET /execucoes/{osUuid}`, `GET /execucoes/{osUuid}/historico`, `GET /execucoes/{osUuid}/status` | RN-013 | 200, 404 |
| 3.2 | `POST /execucoes/{osUuid}/iniciar-diagnostico`, `/finalizar-diagnostico`, `/iniciar-reparo` | RN-016 | 200, 400, 409 (transição inválida; hoje 422), 503 (OS indisponível). Cada comando chama a OS por REST com token de serviço |
| 3.3 | `POST /execucoes/{osUuid}/simular-aprovacao` | RN-015 | 200; **403 fora de dev ou teste local** |
| 3.4 | `POST /execucoes/{osUuid}/pausar` `{motivo}`, `/retomar` | RN-057 | 200, 409. Pausa **interna**: nenhum evento para a OS |
| 3.5 | `POST /execucoes/{osUuid}/finalizar` | RN-007, RN-008 | **202** `{eventId, mensagem}`; grava `ExecucaoFinalizada` no outbox |
| 3.6 | `POST /execucoes/{osUuid}/reprocessar-finalizacao` | RN-008 | 202; reenvia o **mesmo `eventId`**; a OS não pode tratá-lo como duplicado se o primeiro processamento não concluiu |
| 3.7 | `GET /fila?fase&status&mecanicoUuid&prioridade&page&size`, `GET /fila/{osUuid}` | RN-013 | 200, 404. Ordem: Em execução, **Aguardando execução**, Aguardando aprovação, Em diagnóstico, Recebida; **dentro de cada status, a prioridade manual (0 a 9, **9 é a mais alta**, decidido na CR-007) e, em seguida, a mais antiga**; **fora da fila**: finalizadas, entregues e as execuções em `FINALIZACAO_SOLICITADA` e `FALHA_FINALIZACAO` (CR-007). Filtro `prioridade` |
| 3.8 | `POST /fila` `{osUuid, clienteUuid, veiculoUuid, descricaoProblema, prioridade?, observacao?}` | — | 201 criada, 200 já existente, 409 (admissão divergente) |
| 3.9 | `PATCH /fila/{osUuid}/prioridade`, `PATCH /fila/{osUuid}/mecanico` | — | 200, 400, 404 |

Não existe comando de cancelamento: o cancelamento chega por `OSCancelada` e encerra a execução (RN-009; D-01).

## 4. Registry-Service (`/api/v4`)

Fonte: Registry §3 @2305a99. Cada recurso (`clientes`, `veiculos`, `pecas`, `servicos`) tem `POST`, `GET` (lista paginada com filtros), `GET /{uuid}`, `PUT /{uuid}`, `DELETE /{uuid}` e `PATCH /{uuid}/reativar`.

| # | Método e caminho | RN | Códigos e observação | Estado |
|---|---|---|---|---|
| 4.1 | `POST /clientes` `{nome, cpf, email, telefone, endereco{logradouro, numero?, complemento?, bairro?, cidade, uf, cep}}` | RN-030, RN-035, RN-058, RN-061 | 201; 400 (CPF com dígitos verificadores inválidos, ou **telefone ausente ou fora do formato**: ERR-017); **409** (CPF já pertence a cliente ativo). `cpf` e `telefone` obrigatórios; sem `tipoPessoa` nem `cnpj` (ADR-016). `numero` e `bairro` opcionais. **`telefone`: somente dígitos, 10 ou 11, com DDD e sem DDI** (CR-004, RN-061), por exemplo `11987654321`; com DDI (`55...`), máscara, espaços ou outro tamanho: 400. O Registry guarda o número sem DDI e o Billing acrescenta `55` ao enviar (§6.6) | alterado (hoje `telefone` é opcional) |
| 4.2 | `PUT /clientes/{uuid}` | RN-034, RN-061 | 200; **não altera** o CPF (usuário comum); `telefone` segue obrigatório e no mesmo formato (400 se removido ou fora do formato) | existente |
| 4.3 | `PATCH /clientes/{uuid}/documento` `{valorNovo}` | RN-034, RN-058 | 200; 400 (CPF inválido); 409 (já pertence a outro ativo); 403 (não administrador). Corrige **só o CPF** (CR-003, ADR-016); sem campo `campo`. Grava `clientes_correcoes_documento` com quem, quando e valor anterior | novo |
| 4.4 | `DELETE /clientes/{uuid}`, `DELETE /pecas/{uuid}` | RN-031 | 204; **409** se há OS que não esteja Entregue ou Cancelada, consultada na OS (rota 1.15) antes de excluir. Se a OS não responder: 503 (não exclui) | alterado (D-23) |
| 4.5 | `DELETE /clientes/{uuid}` (efeito) | RN-032 | Inativa também os veículos do cliente | alterado |
| 4.6 | `PATCH /veiculos/{uuid}/reativar` | RN-032 | 204; **409** se o cliente está inativo | existente |
| 4.7 | `GET /{recurso}/{uuid}` | RN-033 | 200 **inclusive para registro inativo**, com `isActive: false`; 404 só se nunca existiu | existente |
| 4.8 | `POST /veiculos` `{clienteUuid, placa, marca, modelo, ano}` | RN-005 | 201, 404, 409 (cliente inativo ou placa duplicada) | existente |
| 4.9 | `POST /pecas`, `POST /servicos` | RN-021 | 201; 400 se `valorUnitario <= 0` | existente |
| 4.10 | `POST /internal/pecas/batch` `{pecaUuids[1..100]}` | RN-043 | 200 `{pecas[{uuid, codigo, descricao, valorUnitario, isActive}], naoEncontradas[]}`; token `service:supplies-purchase` | existente |
| 4.11 | `POST /usuarios-equipe` `{usuario, nome, senha, perfil}` (**rota e campos propostos**, CR-008) | RN-063, RN-046 | 201 `{uuid, usuario, nome, perfil, isActive}` (**nunca devolve a senha nem o hash**); 400 (campo ausente ou fora do formato, `perfil` fora de `recepcionista`, `mecanico`, `almoxarife` e `administrador`: ERR-018, proposto); **409** (usuário já existe entre os ativos: ERR-080, proposto); **403** (só o **administrador** cadastra: ERR-081, proposto). A senha chega em claro só neste request (TLS), é guardada **só como hash** (`DATA_MODEL.md` §2.3.5) e nunca vai para log. O **primeiro administrador não passa por este endpoint**: nasce do seed do Registry (ADR-003). Troca de senha, edição, inativação e listagem de usuários da equipe **não foram decididas** (`ARCHITECTURE.md` §9.3) | novo |
| 4.12 | `POST /internal/auth/clientes/consulta` `{cpf}` | RN-062 | 200 `{uuid, nome, ativo, perfil}`, 400, 401, 403, 404 (CPF sem cadastro). Só o perfil `service:auth` | novo (CR-011) |
| 4.13 | `POST /internal/auth/equipe/verificacao` `{usuario, senha}` | RN-063 | 200 `{uuid, nome, perfil}`, 400, 401 (usuário inexistente, inativo ou senha errada, sem distinguir), 403. Só o perfil `service:auth`; o hash da senha nunca é devolvido | novo (CR-011) |

**Perfil do cliente (RN-062, CR-008):** o cadastro do cliente (4.1, 4.2) **não aceita nem devolve perfil**: o perfil do cliente no token é só `cliente`, valor único e **não editável**; não existe endpoint de alteração de perfil.

Resposta de `ClienteResponse`: `uuid`, `nome`, `cpf`, `email`, `telefone`, `endereco{...}`, `isActive`, carimbos.

## 5. Supplies-Service (`/api/v4`)

Fonte: Supplies §3 @1b286b3.

| # | Método e caminho | RN | Códigos e observação | Estado |
|---|---|---|---|---|
| 5.1 | `POST /internal/estoque/movimentos` `{pecaUuid, tipo, quantidade, origem, referenciaUuid?, idempotencyKey}` | RN-010, RN-011, RN-043 | 201 aplicado, 200 repetido (`idempotente: true`), 400, 404/409 (peça inexistente ou inativa no Registry: RN-043), **409** em `CONSUMO`, `LIBERACAO` e `DEBITO` sem saldo. **`RESERVA` sem saldo é aceita** (sem 409): a resposta indica `reservaPendente` e a quantidade faltante, e o serviço abre requisição `ORDEM_SERVICO` (RN-011, RN-044). **A OS não chama mais este endpoint** para reservar: o pedido de reserva chega por evento (§6.2) e o Supplies registra a reserva pendente no ledger. **Decidido na CR-007 (PEND-014a): o endpoint é mantido para uso operacional do almoxarife**, sem chamador entre serviços; como a baixa manual é só do almoxarife (RN-037 prevalece), o administrador não o usa por herança (`SECURITY.md` §2.2). Peça inexistente ou inativa na **reserva pedida pela OS** gera `ReservaPecasRecusada` (§6.4, RN-043) | alterado |
| 5.2 | `GET /internal/estoque/{pecaUuid}`; `GET /internal/estoque/abaixo-minimo?page&size` | RN-038, RN-043 | 200; recusa peça inexistente ou inativa | alterado |
| 5.3 | `PUT /estoque/{pecaUuid}/minimo` `{estoqueMinimo >= 0}` | RN-038, RN-039 | 200; reavalia e abre requisição se `disponivel < minimo` (e `minimo > 0`, peça ativa) **e não houver requisição `ESTOQUE_MINIMO` pendente (`ABERTA` ou `ENVIADA`) para a peça** (CR-005); havendo, não abre outra e a resposta segue 200, sem erro | novo |
| 5.4 | `POST /estoque/{pecaUuid}/baixas` `{quantidade, motivo}` | RN-037, RN-039 | 201; 409 sem saldo. Somente almoxarife. Gera `DEBITO` com origem `AJUSTE` | novo |
| 5.5 | `POST /requisicoes-compra` `{itens[{pecaUuid, quantidade}], observacao?, motivo?}` | RN-038, RN-044, RN-045 | 201; **400 se mais de 100 itens**, com mensagem clara (RN-045); 404/409 (peça inexistente ou inativa); **409 se `motivo = ESTOQUE_MINIMO` e já há requisição desse motivo pendente (`ABERTA` ou `ENVIADA`) para a peça** (RN-038, CR-005; índice único parcial, `DATA_MODEL.md` §2.4.3); 503 (Registry) | existente |
| 5.6 | `POST /requisicoes-compra/{uuid}/aprovar` | RN-060, RN-044 | 200; **403 para qualquer perfil que não seja administrador**; 409 se não está pendente (pendente = `ABERTA` ou `ENVIADA`, decidido na CR-003; `DATA_MODEL.md` §2.4.3); leva a aprovada (`COMPRA_APROVADA`). Registra `APROVADO_POR` e `APROVADO_EM` | novo |
| 5.7 | `POST /requisicoes-compra/{uuid}/enviar`, `/receber`, `/cancelar`; `GET /requisicoes-compra?page&size&status&motivo&pecaUuid`; `GET /requisicoes-compra/{uuid}` | RN-044 | 200, 404, 409. `receber` só após a aprovação e leva a recebida (`PRODUTO_RECEBIDO`); cancelar requisição `ORDEM_SERVICO` segue proibido | alterado |
| 5.8 | `POST /nf-entrada` `{requisicaoUuid, chaveAcesso, valorTotal, fornecedorNome}` | RN-040, RN-041 | 201; 400 (**total diferente da soma dos itens**, RN-041); sem CNPJ do fornecedor (ADR-016); 404; **409** (requisição já tem NF ativa, RN-040; ou requisição não recebida/aprovada) | alterado |
| 5.9 | `GET /nf-entrada?page&size&status&requisicaoUuid&chaveAcesso`; `GET /nf-entrada/{uuid}` | — | 200, 404 | existente |
| 5.10 | `POST /nf-entrada/{uuid}/cancelar` `{motivo}` | RN-042 | 200; 400; **409** se o disponível ficar abaixo de zero (rollback) | existente |

Reação a eventos e a movimentos (sem endpoint próprio): **a reavaliação do mínimo a cada movimentação** abre a requisição `ESTOQUE_MINIMO` só se não houver uma pendente para a peça (RN-038, CR-005). `ReservaPecasSolicitada` (proposto) gera `RESERVA` das peças pedidas, com reserva pendente e requisição se faltar saldo (RN-011); `OSFinalizada` gera `CONSUMO` das peças reservadas da OS; `OSCancelada` gera `LIBERACAO` das reservas e `CREDITO` das já consumidas (RN-036, RN-004); `OsTransitioned` com `statusAnterior = FINALIZADA` e `statusNovo = EM_EXECUCAO` **desfaz a baixa** (`CREDITO` e nova `RESERVA`, RN-014; proposto). Chaves de idempotência: `os:{osUuid}:{tipo}:{pecaUuid}`, e na reserva `os:{osUuid}:reserva:{orcamentoUuid ou eventId}:{pecaUuid}` (mais granular, para a reaprovação), com o `eventId` do `OSFinalizada` no consumo e no desfazer, porque a OS pode finalizar mais de uma vez.

## 6. Eventos (Saga coreografada, RN-049 e ADR-010)

### 6.1 Envelope comum e topologia

Todo evento é JSON com `eventId` (UUID, idempotência), `eventType`, `version`, `osUuid`, `occurredAt` (UTC) e os campos do tipo. `MessageGroupId` = `osUuid` (ordem por OS); `MessageDeduplicationId` = `eventId`; atributo SNS/SQS `eventType` usado nos filtros. Entrega *at-least-once*; todo consumidor é idempotente por `eventId` (`processed_events`, gravado na **mesma transação** da mudança de negócio).

| Recurso | Dono | Quem escreve | Quem lê |
|---|---|---|---|
| Tópico SNS FIFO `os-events.fifo` | OS | OS | filas de Billing, Execution e Supplies (filtro por `eventType`) |
| Fila `os-inbound.fifo` (+ DLQ) | OS | Billing, Execution, **Supplies** (envio direto; Supplies **novo**, CR-003) | OS |
| Fila `billing-os-events.fifo` (+ DLQ) | Billing | tópico da OS | Billing |
| Fila `execution-os-events.fifo` (+ DLQ) | Execution | tópico da OS | Execution (hoje só no LocalStack, sem Terraform) |
| Fila `supplies-os-events.fifo` (+ DLQ) | Supplies | tópico da OS | Supplies (**nova**; **nome proposto**) |

Mensagem inválida ou incompleta (JSON ilegível, `eventId` ou `osUuid` ausente) **vai direto à DLQ, com registro, sem novas entregas** (RN-047); falha definitiva de processamento gera alerta e métrica (RN-048). Tipos desconhecidos são ignorados e registrados.

### 6.2 Eventos publicados pela OS (`os-events.fifo`)

| eventType | Disparo | Campos | Consumidores | RN |
|---|---|---|---|---|
| `OrdemDeServicoCriada` | `POST /os` | clienteUuid, veiculoUuid, descricaoProblema | Execution | RN-005 |
| `DiagnosticoFinalizado` | `finalizar-diagnostico` | clienteUuid, descricao, itens[{referenciaUuid, tipo, descricao, valorUnitario, quantidade}], valorTotal | Billing | RN-016 |
| `OSExecucaoIniciada` | `iniciar-execucao` | mecanicoUuid, observacao | Execution | — |
| **`ReservaPecasSolicitada`** (nome proposto) | OS consome `OrcamentoAprovado` (inicial ou adendo) e vai a `AGUARDANDO_EXECUCAO` (ou segue em execução, no adendo; também na **reaprovação** depois de uma recusa, CR-004) | orcamentoUuid, tipo, itens[{pecaUuid, quantidade}] (só peças) | Supplies: reserva, com **reserva pendente** e requisição se faltar saldo; se a peça não existe ou está inativa no Registry, o Supplies responde com `ReservaPecasRecusada` (§6.4) | RN-010, RN-011 |
| **`RefazerOrcamentoSolicitado`** (nome proposto, CR-004) | OS consome `ReservaPecasRecusada` e aplica a compensação (§6.4) | orcamentoUuid (o recusado), tipo (`INICIAL`/`ADENDO`), itens recusados[{pecaUuid, motivo}] | Billing: inicial, cancela o orçamento aprovado e gera um novo com prazo de 72 h; adendo, volta o adendo a `PENDENTE` com o prazo de 72 h **recomeçando** (§2, §6.3; CR-005). Na emissão, a OS já retirou do escopo os itens do adendo pela referência `os_itens.ORCAMENTO_ORIGEM_UUID = orcamentoUuid` | RN-043 |
| `OSFinalizada` | consumo de `ExecucaoFinalizada` | clienteUuid, orcamentoUuid, valorTotal | Billing (cobrança automática), Supplies (baixa), Execution (confirma) | RN-007, RN-036 |
| `OSCancelada` | cancelar, ou `OrcamentoReprovado`/`Expirado` do orçamento inicial | orcamentoUuid, motivo | Billing, Supplies, Execution | RN-001, RN-004, RN-009 |
| `OSEntregue` | `entregar` | recebidoPor | auditoria | RN-003 |
| `OsTransitioned` | toda mudança de status, **inclusive a compensação da RN-014** | statusAnterior, statusNovo, observacao, usuarioId, perfil | Execution (reconcilia status; na compensação, reabre em `EM_REPARO`); **Supplies** (só `statusAnterior = FINALIZADA` **e `statusNovo = EM_EXECUCAO`**, desfaz a baixa; a transição `FINALIZADA` → `ENTREGUE` nunca desfaz; proposto) | RN-006, RN-014 |

### 6.3 Eventos publicados pelo Billing (para `os-inbound.fifo`)

| eventType | Disparo | Campos | Efeito na OS | RN |
|---|---|---|---|---|
| `OrcamentoGerado` | orçamento criado pelo diagnóstico, adendo emitido, ou **novo orçamento gerado depois da recusa de reserva** (CR-004) | orcamentoUuid, tipo (`INICIAL`/`ADENDO`), valorTotal, itens, expiraEm, `substituiOrcamentoUuid?` (proposto; presente no orçamento refeito) | Liga o orçamento à OS (no refeito, **troca** o `ORCAMENTO_UUID` pelo novo) e expõe o detalhamento | RN-012, RN-016, RN-020, RN-043 |
| `OrcamentoAprovado` | cliente aprova (inclusive o orçamento refeito ou o adendo devolvido a pendente, CR-004) | orcamentoUuid, tipo | Inicial: leva a OS a `AGUARDANDO_EXECUCAO` (na reaprovação, vindo de `AGUARDANDO_APROVACAO`) e a OS publica `ReservaPecasSolicitada`. **Adendo: atualiza o escopo**: os itens entram na OS com `ORCAMENTO_ORIGEM_UUID` = `orcamentoUuid` do adendo (CR-005), e as peças novas são reservadas | RN-020, RN-029 |
| `OrcamentoReprovado` | cliente reprova | orcamentoUuid, tipo, `motivo?` (opcional) | Inicial: cancela a OS. **Adendo: descarta o item adicional e segue o escopo original (não cancela)**: a OS **retira os itens cujo `ORCAMENTO_ORIGEM_UUID` é o `orcamentoUuid` do adendo recusado** (CR-005) | RN-019, RN-020 |
| `OrcamentoExpirado` | 72 h sem aprovação | orcamentoUuid, tipo | Inicial: cancela a OS e o cliente é avisado. Adendo: igual a reprovado (a OS retira os itens do adendo pela referência de origem, CR-005) | RN-017, RN-059 |
| `PagamentoConfirmado` | Mercado Pago `approved` (webhook ou sincronização) | orcamentoUuid, pedidoUuid, valor, pagoEm, **`entregaLiberada`** (boolean; **nome proposto**, mecanismo decidido na CR-004) | Registra o pagamento. **A OS apenas aplica** `entregaLiberada`, sem consultar o Billing: só libera a entrega (`statusEntrega = LIBERADA_PARA_ENTREGA`) quando `true`, isto é, quando o Billing apurou que o orçamento original **e todos os adendos aprovados** estão pagos (RN-059, CR-003); com `false` mantém `NAO_LIBERADA`. Não avança status da OS | RN-022, RN-029, RN-059 |
| `PagamentoEstornado` | estorno de pagamento pago | orcamentoUuid, pedidoUuid, valor | Se ainda não entregue, `statusEntrega` volta a `NAO_LIBERADA` | RN-026 |
| **`CobrancaFalhou`** (nome proposto) | cobrança automática falhou ao finalizar a OS | orcamentoUuid, motivoFalha, tentativa | **Compensação (CR-001, CR-002):** a OS volta ao status anterior à finalização (`EM_EXECUCAO`) e publica `OsTransitioned`; o Supplies **desfaz a baixa** e o Execution **reabre a execução em `EM_REPARO`**; sem chamada direta entre os serviços | RN-014, RN-049, CR-001, CR-002 |

O nome `CobrancaFalhou` foi mantido: segue a convenção em passado dos demais eventos. É **proposto** (o requisito exige o evento, não o nome) e o operador ainda pode ajustá-lo. A compensação só vale se a OS ainda está `FINALIZADA` (nunca reverte OS `ENTREGUE`).

### 6.4 Eventos publicados pelo Execution e pelo Supplies (para `os-inbound.fifo`)

| eventType | Disparo | Campos | Efeito | RN |
|---|---|---|---|---|
| `ExecucaoFinalizada` v1.0 | `POST /execucoes/{osUuid}/finalizar` e `/reprocessar-finalizacao` (**mesmo `eventId`**) | osUuid, execucaoUuid, mecanicoUuid?, observacao?, finalizadaEm | A OS finaliza (`FINALIZADA`) e publica `OSFinalizada`. Hoje a OS descarta o tipo e marca-o como processado (C-08) | RN-007, RN-008 |

| **`ReservaPecasRecusada`** (nome proposto), publicado pelo **Supplies** | o Supplies recusa a reserva pedida por `ReservaPecasSolicitada` porque a peça não existe ou está inativa no Registry (RN-043); os itens já reservados do pedido são desfeitos (RN-010) | osUuid, orcamentoUuid, tipo, itens recusados[{pecaUuid, motivo}] | **Compensação (CR-003, CR-004).** *`tipo = INICIAL`:* a OS em `AGUARDANDO_EXECUCAO` volta a `AGUARDANDO_APROVACAO`, publica `OsTransitioned` (perfil `SISTEMA` no histórico; o Execution tira a OS da fila) e `RefazerOrcamentoSolicitado` (§6.2; o Billing cancela o orçamento aprovado e gera outro). *`tipo = ADENDO` com a OS `EM_EXECUCAO`:* a OS **continua `EM_EXECUCAO`** (sem `OsTransitioned`) e só publica `RefazerOrcamentoSolicitado`; só o adendo volta a pendente de aprovação | RN-043, RN-049, CR-003, CR-004 |

Schema versionado em `Mekano-Execution-Service-API/docs/events/schemas/ExecucaoFinalizada.json`. Reenvio: a OS grava `processed_events` **só depois** de finalizar; reenvio de evento que ainda não foi aplicado não é tratado como duplicado e não se perde (RN-008).

### 6.5 Consumo por serviço (alvo)

| Serviço | Consome | Origem |
|---|---|---|
| OS | `OrcamentoGerado`, `OrcamentoAprovado`, `OrcamentoReprovado`, `OrcamentoExpirado`, `PagamentoConfirmado`, `PagamentoEstornado`, `CobrancaFalhou`, `ExecucaoFinalizada`, **`ReservaPecasRecusada`** (proposto, do Supplies) | `os-inbound.fifo` |
| Billing | `DiagnosticoFinalizado`, `OSFinalizada`, `OSCancelada`, **`RefazerOrcamentoSolicitado`** (nome proposto, CR-004) | `billing-os-events.fifo` (o filtro de assinatura hoje só traz `DiagnosticoFinalizado`, C-05) |
| Execution | `OrdemDeServicoCriada`, `OsTransitioned` (inclui a volta a `AGUARDANDO_APROVACAO`, que tira a OS da fila, e a reaprovação, que a recria, CR-004), `OSExecucaoIniciada`, `OSFinalizada`, `OSCancelada` | `execution-os-events.fifo` |
| Supplies | `ReservaPecasSolicitada` (proposto), `OSFinalizada`, `OSCancelada`, `OsTransitioned` | `supplies-os-events.fifo` (nome proposto) |
| Registry | nenhum (REST apenas) | — |

### 6.6 Avisos por WhatsApp (Evolution API)

O **Billing envia os avisos**, por **WhatsApp**, pela **Evolution API** (CR-003, RN-028, RN-024, RN-061; a CR-002 havia escolhido e-mail e foi corrigida): cada evento do Billing dispara a mensagem correspondente. Não há endpoint. O **telefone do cliente** vem do Registry, por REST, a partir do `CLIENTE_UUID` do orçamento (§7); o Billing **não o guarda**. O **número da recepção** é **configuração do Billing** (RN-061). Nenhum serviço envia aviso hoje (D-27).

**Formato do número (RN-061, CR-004):** o telefone do cliente e o número da recepção têm **10 ou 11 dígitos, com DDD e sem DDI**; ao enviar, o Billing **acrescenta `55`** (por exemplo, `11987654321` vira `5511987654321` na chamada à Evolution API). O número da recepção fora do formato é erro de configuração do Billing (validado na inicialização; **proposto**), e o do cliente fora do formato é recusado no cadastro com 400 (§4.1).

**Falha de envio (RN-028, CR-004):** a falha **não desfaz o fato de negócio** já gravado e publicado (orçamento, aprovação, expiração, pagamento). O Billing **registra o aviso** (`avisos_whatsapp`, nome proposto, `DATA_MODEL.md` §2.2.7, com `EVENT_ID`, destinatário, status e tentativas), **tenta reenviar até 3 vezes, após 1, 5 e 15 minutos** (job do Billing; decidido na CR-005, com os intervalos configuráveis tendo esses valores como padrão) e, **persistindo a falha** depois do 3º reenvio, marca `FALHA_DEFINITIVA` e **gera alerta e métrica** (RN-048). Falha ao consultar o telefone no Registry conta como falha de envio. O registro e os logs **não trazem o telefone**. Não há endpoint nem evento novo para isso.

| Evento do Billing | Destinatário | Mensagem (texto **proposto**) | RN |
|---|---|---|---|
| `OrcamentoGerado` (inicial ou adendo) | Cliente | "Mekano: o orçamento da sua OS está pronto, no valor de R$ {valor}. Ele vale por 72 horas; aprove ou recuse para seguirmos." | RN-028 |
| `OrcamentoAprovado` | Cliente | "Mekano: recebemos a aprovação do orçamento da sua OS. Vamos seguir com o serviço." | RN-028 |
| `OrcamentoExpirado` | Cliente | "Mekano: o orçamento da sua OS expirou sem resposta em 72 horas e a OS foi cancelada. Fale com a recepção se ainda quiser o serviço." | RN-017, RN-028 |
| `PagamentoConfirmado` | Cliente | "Mekano: pagamento de R$ {valor} confirmado. Obrigado!" (ou, se ainda faltar pagar adendo, informa que a entrega só é liberada com tudo pago) | RN-028, RN-059 |
| Pedido de pagamento recusado ou expirado | **Recepção** | "Mekano: o pagamento da OS {osUuid} foi recusado ou expirou; a entrega segue bloqueada. Gere uma nova cobrança." | RN-024 |

Ponto **proposto** (não decidido): os textos acima são sugestão. O reenvio (3 vezes, após 1, 5 e 15 minutos) está **decidido** (CR-005). **Onde roda a Evolution API (CR-007, PEND-013):** é implantada pelo repositório do Billing, com a instância `mekano` e a chave em segredo (`ARCHITECTURE.md` §6.2); a URL e o formato exato da chamada ficam na configuração do Billing. O orçamento refeito dispara o aviso de `OrcamentoGerado` de novo, ao cliente.

## 7. Contratos REST entre serviços

| De para | Chamada | Contrato | RN | Estado (HEAD) |
|---|---|---|---|---|
| OS para Registry | `GET /api/v4/{clientes,veiculos,servicos,pecas}/{uuid}` | `{uuid, isActive, ...}`; veículo traz `clienteUuid`; 404 inexistente; inativo conta como inexistente na OS; cache da OS de 60 s (peças, clientes) e 120 s (serviços), com atraso de até 2 min aceito (ADR-008) | RN-005, RN-033 | compatível (C-01) |
| ~~OS para Supplies~~ | ~~`POST /api/v4/internal/estoque/movimentos`~~ | **Removida** (CR-002): a reserva, a baixa e a liberação passam a eventos da OS (§6.2); o Supplies guarda a reserva pendente | RN-010, RN-011, RN-036 | C-02 deixa de se aplicar |
| Billing para Registry | `GET /api/v4/clientes/{uuid}` | Obtém o **telefone** do cliente (10 ou 11 dígitos, sem DDI) para o aviso por WhatsApp (RN-028, RN-061); o Billing não o guarda; token `service:billing`; devolve também cliente inativo (RN-033). **Proposto** | RN-028, RN-061 | novo |
| Registry para OS | `GET /api/v1/internal/os/nao-encerradas` (**rota proposta**) | §1.15 | RN-031 | novo |
| Supplies para Registry | `POST /api/v4/internal/pecas/batch` | §4.10; Supplies trata o limite de 100 | RN-043 | compatível (C-03) |
| Execution para OS | `GET /os/{id}/status` (agora autenticado), `PUT iniciar-diagnostico`, `finalizar-diagnostico`, `iniciar-execucao` | token `service:execution` | RN-046 | compatível, sem token (C-06, C-12) |
| Billing para Mercado Pago | Orders API (POS pré-cadastrado) e webhook | credencial `MERCADO_PAGO_ACCESS_TOKEN` em segredo | RN-022, RN-027 | em uso (C-13) |
| Billing para Evolution API | Envio de WhatsApp ao cliente e à recepção | §6.6; número com DDI `55` acrescentado ao enviar; falha registra, reenvia e alerta sem desfazer o fato de negócio; credencial (URL, chave, instância) em segredo; número da recepção em configuração do Billing; a API é implantada pelo repositório do Billing, instância `mekano` (`ARCHITECTURE.md` §6.2, CR-007) | RN-028, RN-024, RN-061 | novo |
| Supplies para `os-inbound.fifo` | `SendMessage` de `ReservaPecasRecusada` (proposto) | §6.4; via outbox do Supplies | RN-043 | novo |
| Função de login (Mekano-Serverless) para Registry | **REST interno** (rotas 4.12 e 4.13), token `service:auth` | ADR-025, CR-011; CPF e senha no corpo; Registry indisponível resulta em 503 no login | RN-062, RN-063 | alterado |
| Função de login (Mekano-Serverless) para sua tabela de tentativas | DynamoDB `login_tentativas` (**proposto**; não é REST) | Registra tentativas erradas e bloqueios por CPF ou usuário e por origem (`DATA_MODEL.md` §2.6, RN-064) | RN-064 | novo |

Falha parcial na reserva (RN-010): o Supplies aplica o pedido de reserva em **uma transação** (tudo ou nada), de modo que a falha de um item desfaz os anteriores. A reserva sem saldo não é falha: fica pendente (RN-011).

## 8. Value Objects (Enums)

#### StatusOS (OS)

| Valor | Descrição |
|---|---|
| `RECEBIDA` | OS aberta |
| `EM_DIAGNOSTICO` | Diagnóstico iniciado |
| `AGUARDANDO_APROVACAO` | Orçamento enviado ao cliente |
| `AGUARDANDO_EXECUCAO` | Orçamento aprovado, antes de iniciar a execução. Faz parte do ciclo e da fila, abaixo de Em execução (RN-013, CR-002), e consta da lista do REQUIREMENTS §4 (CR-005). Volta a `AGUARDANDO_APROVACAO` se o Supplies recusar a reserva (RN-043, CR-003) |
| `EM_EXECUCAO` | Execução iniciada; pode ser cancelada (RN-001) |
| `FINALIZADA` | Execução concluída; não pode ser cancelada (RN-002) |
| `ENTREGUE` | Veículo devolvido; alcançável a partir de `FINALIZADA` (com entrega liberada) e de `CANCELADA` (sem exigir liberação de pagamento, RN-003, CR-005) |
| `CANCELADA` | OS cancelada antes de `FINALIZADA` |

Transições alvo: `RECEBIDA` → `EM_DIAGNOSTICO` → `AGUARDANDO_APROVACAO` → `AGUARDANDO_EXECUCAO` → `EM_EXECUCAO` → `FINALIZADA` → `ENTREGUE`; qualquer um dos cinco primeiros estados até `EM_EXECUCAO` → `CANCELADA`; `CANCELADA` → `ENTREGUE` (mesmo com `statusEntrega = NAO_LIBERADA`, CR-005); compensação RN-014: `FINALIZADA` → status anterior; **compensação RN-043 (CR-003): `AGUARDANDO_EXECUCAO` → `AGUARDANDO_APROVACAO`** quando o Supplies recusa a reserva (`ReservaPecasRecusada`, proposto), registrada com perfil `SISTEMA`. **Na recusa vinda de adendo com a OS `EM_EXECUCAO`, a OS não muda de status** (CR-004).

#### StatusEntrega: `NAO_LIBERADA`, `LIBERADA_PARA_ENTREGA`, `ENTREGUE`. `NAO_LIBERADA` é o estado "aguardando pagamento" (RN-024), que inclui o adendo aprovado não pago (RN-059); não há status novo da OS.

#### StatusOrcamento: `PENDENTE`, `APROVADO`, `REPROVADO`, `EXPIRADO`, `CANCELADO` (proposto, CR-004: orçamento aprovado cancelado e substituído por outro quando o Supplies recusa a reserva, RN-043). **TipoOrcamento:** `INICIAL`, `ADENDO`. **StatusAviso** (proposto, `avisos_whatsapp`): `PENDENTE`, `ENVIADO`, `FALHA`, `FALHA_DEFINITIVA`.

#### StatusPagamento: `AGUARDANDO_PAGAMENTO`, `CONFIRMADO`, `CANCELADO`. **StatusPedidoPagamento:** `PENDENTE`, `AGUARDANDO_PAGAMENTO`, `PAGO`, `FALHA`, `CANCELADO`, `EXPIRADO`, `ESTORNADO`.

#### StatusExecucao (10 estados) e FaseExecucao

`AGUARDANDO_DIAGNOSTICO`, `EM_DIAGNOSTICO`, `AGUARDANDO_APROVACAO`, `AGUARDANDO_REPARO`, `EM_REPARO`, `PAUSADA`, `FINALIZACAO_SOLICITADA`, `FINALIZADA`, `FALHA_FINALIZACAO`, `CANCELADA`; fases `DIAGNOSTICO`, `REPARO`, `ENCERRAMENTO`.

#### Supplies

`TipoMovimentoEstoque`: `CREDITO`, `DEBITO`, `RESERVA`, `LIBERACAO`, `CONSUMO`. `OrigemMovimento`: `NF_ENTRADA`, `NF_ENTRADA_CANCELAMENTO`, `REQUISICAO_COMPRA`, `SEED`, `AJUSTE`, `EXTERNO`. `StatusRequisicao`: `ABERTA`, `ENVIADA`, `COMPRA_APROVADA`, `PRODUTO_RECEBIDO`, `CANCELADA` (sequência de negócio pendente, aprovada, recebida; pendente = `ABERTA` ou `ENVIADA`, CR-003; `DATA_MODEL.md` §2.4.3). `MotivoRequisicao`: `ESTOQUE_MINIMO`, `ORDEM_SERVICO`. `StatusNf`: `ATIVA`, `CANCELADA`.

#### Perfis (RN-046; REQUIREMENTS §2)

`RECEPCIONISTA`, `MECANICO`, `ALMOXARIFE`, `ADMINISTRADOR` (herda os três anteriores), `CLIENTE` (nome de papel desta tabela; **no token é o valor `cliente` em `groups`**, RN-062; pessoa física, identificada por CPF; não há cliente pessoa jurídica, ADR-016), `SISTEMA` (token de serviço). O código atual usa `admin`, `atendente`, `mecanico`, `financeiro`; `financeiro` deixa de existir. O mapeamento está em `SECURITY.md` §2.

## 9. Cobertura das RNs em contratos

| RN | Destino |
|---|---|
| RN-001 a RN-004, RN-009 | §1.13, §1.14 (RN-003: Cancelada vai a Entregue sem liberação, CR-005), §6.2, §5 (reação a eventos) |
| RN-028, RN-061 | §2 (efeitos assíncronos), §4.1, §4.2, §6.6 (formato, `55`, falha e reenvio em 3 vezes após 1, 5 e 15 minutos, CR-005), §7 |
| RN-005, RN-006 | §1.1, §6.2 (`OsTransitioned`) |
| RN-007, RN-008 | §1.12, §3.5, §3.6, §6.4 |
| RN-010, RN-011 | §5.1, §6.2 (`ReservaPecasSolicitada`), §7 |
| RN-012 | §1.7, §6.3 (`OrcamentoGerado`) |
| RN-013 | §1.3, §3.7 (a data de entrada da OS recriada na fila é a da recriação, CR-005) |
| RN-014 e CR-001 | §6.3 (`CobrancaFalhou`), §6.2 (`OsTransitioned`) |
| RN-015 | §2.9, §3.3 |
| RN-016 a RN-021, RN-059 | §2.1 a §2.5, §6.3 (RN-059: `entregaLiberada`, informado pelo Billing e aplicado pela OS, §1.14; CR-005: prazo do adendo recomeça, RN-018 sem evento para o cancelado e substituído, RN-020 itens por origem) |
| RN-022 a RN-027, RN-029 | §2.6 a §2.10, §6.3 (RN-059: `entregaLiberada`, §1.14) |
| RN-030 a RN-035, RN-058, RN-061 | §4 |
| RN-036 a RN-045, RN-060 | §5 (RN-038: uma requisição pendente por peça, CR-005), §6.4, §6.5 (RN-043: `ReservaPecasRecusada`, `RefazerOrcamentoSolicitado`, §2 e §6.2) |
| RN-046 | Conventions, §1.5 (almoxarife consulta qualquer OS), `SECURITY.md` |
| RN-062, RN-063, RN-064 | §10 (função de login: `POST /auth/token`; rotas e campos de equipe e de serviço propostos, CR-007), §10.4 (limite de tentativas, `429`, CR-008), §4.11 (cadastro de usuários da equipe, proposto, CR-008), §7, `SECURITY.md` §1.1 e §1.2 |
| RN-013 (CR-007) | §3.7 (9 é a prioridade mais alta; estados de finalização fora da fila) |
| RN-010, RN-011, RN-037 (PEND-014a, CR-007) | §5.1 (`POST /internal/estoque/movimentos` mantido para uso operacional do almoxarife), §5.4 |
| RN-047, RN-048, RN-049, RN-051, RN-056 | §6.1, Conventions |
| RN-050, RN-052 a RN-055 | sem contrato de API; ver `ARCHITECTURE.md` §7 (RN-050 e RN-052 ajustadas pela CR-008, ADR-021) |
| RN-028 (CR-008) | §6.6; o schema próprio da Evolution API no banco do Billing não muda o contrato (`DATA_MODEL.md` §2.2.8) |
| RN-057 | §1.4, §3.4 |

## 10. Função de login (Mekano-Serverless; RN-062, RN-063)

A função de login **está no escopo** (ADR-017). O repositório canônico é o **Mekano-Serverless**; a cópia em `mekano-shared-infra/lambdas/auth` é espelho. Não há API REST de um serviço Quarkus: é uma função serverless atrás de um gateway. Contrato do token em `SECURITY.md` §1.1.

### 10.1 Login do cliente (RN-062)

| Item | Contrato |
|---|---|
| Rota | **`POST /auth/token`** (decidido, ADR-020, PEND-011, CR-007); a rota `POST /api/auth/token` do gateway do `mekano-shared-infra` é só referência e não vale |
| Autenticação | Pública (sem `Authorization`) |
| Request | `{"cpf": "<texto>"}` (JSON; o corpo pode vir em Base64). O CPF aceita máscara; tudo que não é dígito é removido antes de validar |
| Response 200 | `{"access_token": "<jwt>", "token_type": "Bearer", "expires_in": 900}` |
| Response 400 | `{"error": "CPF_REQUIRED" \| "CPF_INVALID" \| "INVALID_JSON", "request_id": "..."}` (CPF ausente ou em branco; CPF sem 11 dígitos, com todos os dígitos iguais ou com dígito verificador inválido; corpo não JSON) |
| Response 401 | `{"error": "AUTHENTICATION_FAILED", "request_id": "..."}`: **mesma resposta** para CPF inexistente e cliente inativo (conta como tentativa errada, §10.4) |
| Response 429 (**proposto**, RN-064) | `{"error": "TOO_MANY_ATTEMPTS", "retry_after_seconds": <n>, "request_id": "..."}` com cabeçalho `Retry-After`: CPF ou origem **bloqueado** por 15 minutos após 5 tentativas erradas (§10.4; ERR-079). Vale **mesmo com o CPF correto** durante o bloqueio |
| Response 500 | `{"error": "INTERNAL_ERROR", "request_id": "..."}` (inclui falta de configuração do banco) |
| Cabeçalhos | `cache-control: no-store` em toda resposta |
| Leitura | Cliente consultado pela **API interna do Registry**, autenticada com o token de serviço `service:auth` (CR-011, ADR-025), rota 4.12; cliente ativo = `ativo` verdadeiro. **O perfil do cliente é só `cliente`, valor único e não editável** (RN-062, CR-008): o claim `groups` do token é sempre `["cliente"]` (`SECURITY.md` §1.1) |
| Estado (HEAD `Mekano-Serverless @ e1d22b8`) | existente; diverge do alvo em banco lido, fonte dos dados e credencial (`SECURITY.md` §1.3) |

Os códigos de erro `400`, `401` e `500` pertencem à função de login e **não** entram no `ERROR_CATALOG.md`. **Exceção (CR-008):** o bloqueio por tentativas (`429`, RN-064) foi catalogado como **ERR-079** (proposto).

### 10.2 Tokens de equipe e de serviço (RN-063)

**Registry indisponível (CR-011, ADR-025):** nos logins de cliente e de equipe, se o Registry não responder, demorar ou responder fora do esperado, a função devolve **503** `{"error": "SERVICE_UNAVAILABLE", "request_id": "..."}` e **não conta tentativa** (RN-064). O Registry marca os seus 404 e 401 de negócio nas rotas 4.12 e 4.13 com o cabeçalho `X-Mekano-Auth-Result`; sem o cabeçalho, a resposta é tratada como 503, para que token recusado ou URL errada não bloqueiem usuários. O identificador `auth` é reservado e não obtém token de serviço.

A **mesma função** emite os tokens da equipe (mecânico, recepção, almoxarife e administrador) e os de serviço, com a mesma chave e o mesmo emissor. **Decidido na CR-007 (PEND-009):** a equipe entra com **usuário e senha cadastrados no Registry**, e cada serviço com **identificador e segredo guardados no Secrets Manager**. Não foi decidido o desenho das rotas nem dos campos; **tudo na tabela abaixo é proposto**. No código atual a função não emite esses tokens.

| Item | Equipe (**proposto**) | Serviço (**proposto**) |
|---|---|---|
| Rota | `POST /auth/token/equipe` | `POST /auth/token/servico` |
| Autenticação | Pública (sem `Authorization`); a prova é o usuário e a senha | Pública (sem `Authorization`); a prova é o identificador e o segredo |
| Request | `{"usuario": "<texto>", "senha": "<texto>"}` (JSON) | `{"identificador": "<texto>", "segredo": "<texto>"}` (JSON) |
| Response 200 | `{"access_token": "<jwt>", "token_type": "Bearer", "expires_in": 900}` | igual |
| Claims | `sub` = UUID do usuário; `name`; `groups` = `[<perfil da equipe>]`; `iss` e `aud` `mekano-api`; `jti`; `iat`, `nbf`, `exp` (validade 900 s, como o cliente) | `sub` = identificador do serviço; `groups` = `["service:<nome>"]`; demais claims como a equipe |
| Response 400 | `{"error": "INVALID_JSON" \| "USUARIO_REQUIRED" \| "SENHA_REQUIRED", "request_id": "..."}` | `{"error": "INVALID_JSON" \| "IDENTIFICADOR_REQUIRED" \| "SEGREDO_REQUIRED", "request_id": "..."}` |
| Response 401 | `{"error": "AUTHENTICATION_FAILED", "request_id": "..."}`: **mesma resposta** para usuário inexistente, usuário inativo e senha errada (conta como tentativa errada, §10.4) | `{"error": "AUTHENTICATION_FAILED", "request_id": "..."}`: **mesma resposta** para identificador desconhecido e segredo errado (conta só para a origem, §10.4) |
| Response 429 (**proposto**, RN-064) | `{"error": "TOO_MANY_ATTEMPTS", "retry_after_seconds": <n>, "request_id": "..."}` e `Retry-After`: usuário ou origem bloqueado por 15 minutos (ERR-079) | igual, só por origem |
| Response 500 | `{"error": "INTERNAL_ERROR", "request_id": "..."}` | igual |
| Cabeçalhos | `cache-control: no-store` em toda resposta | igual |
| Fonte da credencial | Conferida pelo Registry, rota 4.13 (CR-011); senha guardada só como hash (`DATA_MODEL.md` §2.3.5). Cadastro pelo administrador, rota 4.11; primeiro administrador no seed (ADR-003) | Secrets Manager (um segredo por serviço, nome proposto; `SECURITY.md` §1.2) |
| Log | Usuário, senha e token nunca vão para log | Identificador, segredo e token nunca vão para log |

O uso do mesmo caminho `POST /auth/token` com um campo discriminador, em vez de duas rotas, também seria compatível com o requisito; fica a escolha da task (proposto). Como no login do cliente (§10.1), esses códigos de erro pertencem à função de login e **não** entram no `ERROR_CATALOG.md` (salvo o ERR-079). O limite de tentativas está na §10.4 (RN-064, CR-008) e o cadastro dos usuários da equipe é a rota 4.11 (Registry, **proposta**; RN-063, CR-008).

### 10.4 Limite de tentativas de login (RN-064, CR-008)

**Regra (RN-064):** com **5 tentativas erradas** para o mesmo **CPF ou usuário**, ou a partir da mesma **origem**, a função **bloqueia novas tentativas por 15 minutos**. Vale nas três rotas de login (cliente, equipe e serviço). **Interpretações propostas desta tradução** (a RN não as fixa; `DATA_MODEL.md` §2.6):

| Ponto | Proposto |
|---|---|
| Contagem | Dois contadores **independentes**: por CPF (cliente) ou usuário (equipe), e por origem; **qualquer um** que chegue a 5 bloqueia. O login de serviço conta só por origem |
| O que conta | Só o `401 AUTHENTICATION_FAILED` (CPF inexistente, cliente inativo, usuário ou senha errados), **inclusive para CPF ou usuário que não existem**; `400` de formato não conta; login bem-sucedido zera o contador do CPF ou usuário |
| Resposta no bloqueio | **`429 Too Many Requests`** com `{"error": "TOO_MANY_ATTEMPTS", "retry_after_seconds": <n>}` e `Retry-After` (ERR-079). Alternativa compatível: manter `401 AUTHENTICATION_FAILED` também no bloqueio (esconde que há bloqueio); fica a escolha do operador na task |
| Durante o bloqueio | Toda tentativa é recusada **sem consultar o Registry** nem o Secrets Manager, mesmo com a credencial correta; o bloqueio **não é renovado** por novas tentativas |
| Duração | 15 minutos a partir da 5ª tentativa errada; sem erro por 15 minutos, o contador zera |
| Origem | IP informado pelo gateway da função; pode agrupar clientes atrás do mesmo NAT (risco em `SECURITY.md` §6) |
| Onde guarda | DynamoDB `login_tentativas` da função (`DATA_MODEL.md` §2.6); CPF e usuário só como hash |
| Log e métrica | Bloqueio gera log e métrica (sem CPF, usuário nem senha em claro) |

### 10.3 Validação nos serviços (RN-046)

Os 5 serviços validam o JWT (assinatura Ed25519 com a chave pública compartilhada; `iss` e `aud` = `mekano-api`; `exp`) e leem o perfil em `groups`. O consumo do token pelos 5 serviços não está provado no HEAD (nenhum valida hoje). O perfil do cliente em `groups` é sempre `cliente` (RN-062, CR-008).
