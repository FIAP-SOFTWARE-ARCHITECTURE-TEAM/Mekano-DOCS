# Error Catalog — Mekano

> Erros de API previstos em contrato (`API_CONTRACTS.md`). Incidentes de suporte reais, se houver, ficam fora deste catálogo.
> **Last updated:** 20/12/2026 (CR-003, CR-004, CR-005, CR-007, CR-008, ADR-016, ADR-020)

Formato de resposta: `application/problem+json` (`type`, `title`, `status`, `detail`, `instance`; 400 acrescenta `errors[]`). As mensagens abaixo são o texto-alvo em português; a coluna Serviço indica quem as emite.

**Regra de classificação (ADR-004):** ação recusada porque o recurso está em estado que não a permite = **409**. **422** fica para dados válidos que violam regra de negócio independente do estado. Hoje OS, Execution e Billing devolvem 422 em transições inválidas; todos migram para 409 (D-01).

## 1. Erros de validação (400)

| Código | Serviço | Campo | Mensagem | RN | HTTP |
|---|---|---|---|---|---|
| ERR-001 | OS | descricaoProblema | Descrição do problema é obrigatória | RN-005 | 400 |
| ERR-002 | OS | itens[].quantidade | Quantidade deve ser maior que zero | RN-021 | 400 |
| ERR-003 | OS | motivo | Motivo do cancelamento é obrigatório | RN-001 | 400 |
| ERR-004 | OS | recebidoPor | Informe quem recebeu o veículo | RN-003 | 400 |
| ERR-005 | Billing, OS, Registry | valorUnitario | Valor unitário deve ser maior que zero | RN-021 | 400 |
| ERR-006 | Registry | cpf | CPF com dígitos verificadores inválidos | RN-058 | 400 |
| ERR-007 | — | — | _(retirado pela CR-003/ADR-016: o produto não trata CNPJ; código mantido sem renumerar)_ | — | — |
| ERR-008 | — | — | _(retirado pela CR-003/ADR-016: não há tipo de pessoa; código mantido sem renumerar)_ | — | — |
| ERR-009 | — | — | _(retirado pela CR-003/ADR-016: a nota fiscal não tem CNPJ do fornecedor; código mantido sem renumerar)_ | — | — |
| ERR-010 | Supplies | itens | A requisição de compra aceita no máximo 100 itens | RN-045 | 400 |
| ERR-011 | Supplies | valorTotal | O total da nota fiscal não confere com a soma dos itens (quantidade x valor unitário) | RN-041 | 400 |
| ERR-012 | Supplies | estoqueMinimo | Estoque mínimo não pode ser negativo | RN-038 | 400 |
| ERR-013 | Supplies | quantidade | Quantidade deve ser maior que zero | RN-037 | 400 |
| ERR-014 | Execution | prioridade | Prioridade deve estar entre 0 e 9 (9 é a mais alta, CR-007) | RN-013 | 400 |
| ERR-015 | Execution, OS | eventId, osUuid | Mensagem inválida ou incompleta: enviada à fila de erros sem reentrega | RN-047 | (evento) |
| ERR-016 | — | — | _(retirado pela CR-003/ADR-016: a correção de documento é só de CPF, sem campo; código mantido sem renumerar)_ | — | — |
| ERR-017 | Registry | telefone | O telefone do cliente é obrigatório e deve ter 10 ou 11 dígitos, com DDD e sem DDI (**código proposto**; ajustado pela CR-004: cobre telefone ausente e fora do formato, inclusive com DDI, máscara ou espaços) | RN-061 | 400 |
| ERR-018 | Registry | usuario, nome, senha, perfil | Dados do usuário da equipe inválidos: usuário, nome e senha são obrigatórios e o perfil deve ser recepcionista, mecânico, almoxarife ou administrador (**código proposto**, CR-008; endpoint `POST /usuarios-equipe`, `API_CONTRACTS.md` §4.11) | RN-063 | 400 |

O número da recepção (configuração do Billing) fora do formato de 10 ou 11 dígitos não gera resposta HTTP: é erro de configuração, detectado na inicialização do Billing (proposto, RN-061).

ERR-015 não é resposta HTTP: é o tratamento de mensagem inválida (DLQ direta, com log). ERR-007, 008, 009 e 016 foram retirados e não são reutilizados.

## 2. Erros de negócio (422)

| Código | Serviço | Campo | Mensagem | RN | HTTP |
|---|---|---|---|---|---|
| ERR-020 | OS | veiculoUuid | O veículo informado não pertence ao cliente da OS | RN-005 | 422 |

As demais violações de regra de negócio dependem do estado do recurso e estão na seção 4 (409).

## 3. Recurso não encontrado (404)

| Código | Serviço | Campo | Mensagem | RN | HTTP |
|---|---|---|---|---|---|
| ERR-030 | Todos | uuid ou id | Recurso não encontrado | — | 404 |
| ERR-031 | OS | clienteUuid, veiculoUuid, itens[].referenciaUuid | Cliente, veículo, peça ou serviço inexistente ou inativo | RN-005 | 404 |
| ERR-032 | Billing | ordemServicoUuid | A OS informada não existe | RN-018 | 404 |
| ERR-033 | Supplies | pecaUuid | Peça inexistente ou inativa no Registry (na reserva pedida pela OS por evento não há resposta HTTP: a recusa vira `ReservaPecasRecusada`, CR-004) | RN-043 | 404 |
| ERR-034 | Execution | osUuid | OS fora da fila | RN-013 | 404 |

Consulta por identificador **não** devolve 404 para registro inativo no Registry; devolve 200 com `isActive: false` (RN-033).

## 4. Conflito de estado (409)

| Código | Serviço | Campo | Mensagem | RN | HTTP |
|---|---|---|---|---|---|
| ERR-050 | Registry | cpf | O CPF já pertence a outro cliente ativo | RN-058 | 409 |
| ERR-051 | OS | status | A OS Finalizada não pode ser cancelada | RN-002 | 409 |
| ERR-052 | OS | status | Transição de status inválida para a situação atual da OS | RN-001, ADR-004 | 409 |
| ERR-053 | OS | statusEntrega | Entrega bloqueada: aguardando pagamento, pagamento estornado ou adendo aprovado ainda não pago. **Não vale para a OS Cancelada** (RN-003, CR-005): ela vai a Entregue mesmo com `statusEntrega = NAO_LIBERADA`, sem este erro | RN-024, RN-026, RN-059, RN-003 | 409 |
| ERR-054 | OS | status | Dados da OS só podem ser alterados na situação Recebida | — | 409 |
| ERR-055 | Billing | ordemServicoUuid | A OS já possui orçamento vigente | RN-018 | 409 |
| ERR-056 | Billing | status | Orçamento não está pendente (inclui o cancelado e substituído por recusa de reserva, CR-004) ou já venceu; aprovação ou reprovação recusada | RN-017, RN-043 | 409 |
| ERR-057 | Billing | orcamentoUuid | Adendo exige orçamento original aprovado (o adendo é pedido pelo mecânico e emitido pelo Billing) | RN-020 | 409 |
| ERR-058 | Billing | orcamentoUuid | Já existe pagamento válido para este orçamento; o excedente é estornado | RN-023 | 409 |
| ERR-059 | Billing | pedidoUuid | O pedido de pagamento não permite esta ação no estado atual | RN-025 | 409 |
| ERR-060 | Registry | uuid | Exclusão recusada: há OS que não está Entregue nem Cancelada | RN-031 | 409 |
| ERR-061 | Registry | clienteUuid | Veículo não pode ser reativado ou criado com cliente inativo | RN-032 | 409 |
| ERR-062 | Supplies | quantidade | Estoque insuficiente para a operação | RN-010 | 409 |
| ERR-063 | Supplies | requisicaoUuid | A requisição já tem nota fiscal ativa; cancele a anterior | RN-040 | 409 |
| ERR-064 | Supplies | notaFiscalUuid | Cancelamento recusado: o estoque disponível ficaria negativo | RN-042 | 409 |
| ERR-065 | Supplies | requisicaoUuid | A compra deve ser aprovada antes de receber a nota fiscal | RN-044 | 409 |
| ERR-066 | Execution | status | Transição de execução inválida (inclui pausar ou retomar fora do estado permitido) | RN-057, ADR-004 | 409 |
| ERR-067 | Execution | osUuid | OS já admitida com dados divergentes | — | 409 |
| ERR-068 | Supplies | requisicaoUuid | A requisição não está pendente; só a requisição pendente pode ser aprovada | RN-060, RN-044 | 409 |
| ERR-069 | Supplies | pecaUuid | Já existe requisição de compra pendente por estoque mínimo para esta peça (**código proposto**, CR-005). Só vale na criação manual (`POST /requisicoes-compra` com motivo `ESTOQUE_MINIMO`); a abertura automática pela reavaliação do mínimo apenas não abre outra e **não devolve erro** | RN-038 | 409 |

## 5. Autenticação, autorização e dependências (401, 403, 502, 503)

| Código | Serviço | Campo | Mensagem | RN | HTTP |
|---|---|---|---|---|---|
| ERR-070 | Todos | Authorization | Token ausente ou inválido, de cliente, de equipe ou de serviço (inclui `GET /os/{id}/status`, que deixa de ser público) | RN-046, RN-063 | 401 |
| ERR-071 | Todos | perfil | Perfil sem permissão para este endpoint, ou recurso de outro cliente (o cliente consulta só a própria OS; o administrador herda mecânico, recepção e almoxarife, exceto a baixa manual) | RN-046 | 403 |
| ERR-072 | Supplies | perfil | Somente o administrador aprova requisições de compra | RN-060 | 403 |
| ERR-073 | Supplies | perfil | Somente o almoxarife dá baixa manual no estoque (vale também para `POST /internal/estoque/movimentos`, mantido para uso operacional do almoxarife, CR-007; o administrador não herda) | RN-037 | 403 |
| ERR-074 | Registry | perfil | Somente o administrador corrige o CPF | RN-034 | 403 |
| ERR-075 | Execution, Billing | ambiente | Simulação desabilitada neste ambiente | RN-015 | 403 |
| ERR-076 | Billing | x-signature | Assinatura do webhook inválida ou ausente | RN-027 | 401 |
| ERR-077 | Billing | mercadoPago | Falha de comunicação com o Mercado Pago | RN-022 | 502 |
| ERR-078 | Execution, Registry, Supplies, OS | dependência | Serviço dependente indisponível (OS, Registry, função de login) ou recusa do token de serviço; exclusão ou operação não realizada | RN-031 | 503 |
| ERR-082 | OS | — | Recusa 400 ou 409 do Registry repassada com mensagem padrão ("Dados de entrada inválidos", "Operação recusada pelo estado atual do recurso"), sem detalhes internos | — | 400, 409 |
| ERR-079 | Mekano-Serverless (login) | cpf, usuario, origem | Muitas tentativas de login erradas: novas tentativas bloqueadas por 15 minutos (5 tentativas erradas para o mesmo CPF ou usuário, ou da mesma origem). **Código proposto** (CR-008); resposta `429` com `Retry-After` e corpo `{"error": "TOO_MANY_ATTEMPTS", "retry_after_seconds": <n>}` (formato próprio da função, `API_CONTRACTS.md` §10.4). Alternativa compatível: manter `401 AUTHENTICATION_FAILED` no bloqueio | RN-064 | 429 |
| ERR-080 | Registry | usuario | Já existe usuário da equipe ativo com este nome de usuário (**código proposto**, CR-008; `POST /usuarios-equipe`) | RN-063 | 409 |
| ERR-081 | Registry | perfil | Somente o administrador cadastra usuários da equipe (**código proposto**, CR-008) | RN-063 | 403 |

**Função de login (RN-062, RN-063, RN-064, CR-007, CR-008):** as respostas de erro da função de login do Mekano-Serverless (`400 CPF_REQUIRED`, `CPF_INVALID`, `INVALID_JSON` e, **propostos**, os de equipe e de serviço; `401 AUTHENTICATION_FAILED`, uniforme para usuário, senha, identificador ou segredo inválidos; `500 INTERNAL_ERROR`) têm formato próprio, pertencem à função e **não** entram neste catálogo (`API_CONTRACTS.md` §10). **Exceção da CR-008:** o bloqueio por tentativas (RN-064) foi catalogado como **ERR-079** (proposto), a pedido do operador; ERR-018, ERR-080 e ERR-081 são do cadastro de usuários da equipe no Registry (RN-063, propostos). Nenhum ERR novo foi criado pela CR-007. Os serviços respondem `ERR-070` e `ERR-071` ao validar o token de cliente, de equipe ou de serviço.

A função de login também responde **503** `SERVICE_UNAVAILABLE` quando o Registry está indisponível (CR-011, `API_CONTRACTS.md` §10.2).
