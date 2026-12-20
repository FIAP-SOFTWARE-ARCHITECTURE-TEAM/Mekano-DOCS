# REVERSE_STATE — Mekano (checkpoint do reverse)

> Estado do reverse após a rodada 2026-12-17 (BC `Supplies`, Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3 — último BC). Todos os 6 BCs analisados: `legado` (Mekano-API @ 96d66e5), `OS-Service` (@ b368afb), `Billing` (@ 0e34086), `Execution` (@ 45230a7), `Registry` (@ 2305a99) e `Supplies`; `contexts_pending` vazio. Rodada 2026-12-19: +5 BCs (`Serverless` @ e1d22b8, `Infra-K8s` @ 6850983, `Infra-Database` @ 0a0abb2, `Observability` @ 7ca89b9, `SharedInfra` @ f5e0fc4 develop), totalizando 11 BCs; `Mekano-DOCS` está vazio e não foi analisado. `out_of_scope` ficou vazio (a fase 3, antes fora de escopo no charter §9, foi lida a pedido do operador). Em staged, os caminhos raiz abaixo apontam para o BC da rodada corrente; `per_context` mapeia todos.

```json
{
  "layout": "staged",
  "round_date": "2026-12-19",
  "analysis_mode": "full",
  "contexts_analyzed": [
    "legado",
    "OS-Service",
    "Billing",
    "Execution",
    "Registry",
    "Supplies",
    "Serverless",
    "Infra-K8s",
    "Infra-Database",
    "Observability",
    "SharedInfra"
  ],
  "contexts_pending": [],
  "out_of_scope": [],
  "head_per_repo": {
    "Mekano-API": "96d66e5",
    "Mekano-OS-Service-API": "b368afb",
    "Mekano-Billing-Service-API": "0e34086",
    "Mekano-Execution-Service-API": "45230a7",
    "Mekano-Registry-Service-API": "2305a99",
    "Mekano-Supplies-Purchase-Request-Service-API": "1b286b3",
    "Mekano-Serverless": "e1d22b8",
    "Mekano-Infrastructure-K8s": "6850983",
    "Mekano-Infrastructure-Database": "0a0abb2",
    "Mekano-infrastructure-Observability": "7ca89b9",
    "mekano-shared-infra": "f5e0fc4"
  },
  "analyzed_repos": [
    "Mekano-API",
    "Mekano-OS-Service-API",
    "Mekano-Billing-Service-API",
    "Mekano-Execution-Service-API",
    "Mekano-Registry-Service-API",
    "Mekano-Supplies-Purchase-Request-Service-API",
    "Mekano-Serverless",
    "Mekano-Infrastructure-K8s",
    "Mekano-Infrastructure-Database",
    "Mekano-infrastructure-Observability",
    "mekano-shared-infra"
  ],
  "not_analyzed_repos": {
    "Mekano-DOCS": "vazio, sem commits (confirmado em 2026-12-19)"
  },
  "domain_glossary": {
    "OS": {
      "def": "Ordem de Serviço; raiz do atendimento, com 8 estados, pagamento e entrega próprios",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/OrdemDeServico.java:44 @96d66e5]"
    },
    "Orçamento": {
      "def": "Proposta gerada ao fim do diagnóstico, PENDENTE por 72h até aprovação/reprovação",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Orcamento.java:23 @96d66e5]"
    },
    "Saldo reservado": {
      "def": "Quantidade de peça comprometida por orçamento aprovado; disponível = saldo - reservado",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Peca.java:166 @96d66e5]"
    },
    "Estoque mínimo": {
      "def": "Limiar abaixo do qual o disponível dispara requisição de compra automática",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Peca.java:174 @96d66e5]"
    },
    "Requisição de compra": {
      "def": "Pedido de reposição de peças; nasce ABERTA, motivo ORDEM_SERVICO ou ESTOQUE_MINIMO",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/RequisicaoCompra.java:84 @96d66e5]"
    },
    "NF de entrada": {
      "def": "Nota fiscal de compra (44 dígitos) que credita o estoque da requisição recebida",
      "evidencia": "[Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/nfentrada/NfEntradaService.java:79 @96d66e5]"
    },
    "SLA de orçamento": {
      "def": "Prazo de 72h para o cliente decidir; job de 12h expira e cancela a OS",
      "evidencia": "[Mekano-API mekano-infrastructure/src/main/java/com/fiap/mekano/infrastructure/job/SlaExpiryJob.java:38 @96d66e5]"
    },
    "Cobrança": {
      "def": "Estado AGUARDANDO_PAGAMENTO gerado automaticamente ao finalizar a execução",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/OrdemDeServico.java:310 @96d66e5]"
    },
    "Pagamento mock": {
      "def": "Confirmação simulada com referência MOCK-xxxx, acionada manualmente",
      "evidencia": "[Mekano-API mekano-application/src/main/java/com/fiap/mekano/application/service/MockPaymentService.java:60 @96d66e5]"
    },
    "recebidoPor": {
      "def": "Nome de quem retirou o veículo na entrega",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/OrdemDeServico.java:359 @96d66e5]"
    },
    "Perfil": {
      "def": "Role do usuário: admin, atendente, mecanico, almoxarife, financeiro, cliente",
      "evidencia": "[Mekano-API mekano-domain/src/main/java/com/fiap/mekano/domain/model/Role.java:4 @96d66e5]"
    },
    "Evolution API": {
      "def": "Gateway de WhatsApp usado para avisar o cliente e receber sim/não",
      "evidencia": "[Mekano-API mekano-rest/src/main/java/com/fiap/mekano/rest/api/WebhookEvolutionResource.java:44 @96d66e5]"
    },
    "statusEntrega": {
      "def": "Situação da entrega do veículo na OS: NAO_LIBERADA → LIBERADA_PARA_ENTREGA → ENTREGUE (substitui StatusPagamento do legado)",
      "evidencia": "[Mekano-OS-Service-API os-domain/src/main/java/com/fiap/mekano/os/domain/model/StatusEntrega.java:17 @b368afb]"
    },
    "Outbox": {
      "def": "Tabela outbox_events gravada na mesma transação do caso de uso; relay publica no SNS FIFO",
      "evidencia": "[Mekano-OS-Service-API os-infrastructure/src/main/java/com/fiap/mekano/os/infrastructure/event/OutboxEventPublisher.java:35 @b368afb]"
    },
    "os-inbound.fifo": {
      "def": "Fila SQS FIFO de entrada da OS (OrcamentoAprovado/Reprovado/Expirado, PagamentoConfirmado) com DLQ após 5 recebimentos",
      "evidencia": "[Mekano-OS-Service-API terraform/app/messaging.tf:25 @b368afb]"
    },
    "os-events.fifo": {
      "def": "Tópico SNS FIFO onde a OS publica seus 7 eventos (MessageGroupId = osUuid)",
      "evidencia": "[Mekano-OS-Service-API terraform/app/messaging.tf:4 @b368afb]"
    },
    "Snapshot de item": {
      "def": "Descrição e valor unitário copiados do catálogo (Registry) no momento da inclusão do item na OS",
      "evidencia": "[Mekano-OS-Service-API os-application/src/main/java/com/fiap/mekano/os/application/service/ordemdeservico/OrdemDeServicoService.java:310 @b368afb]"
    },
    "Movimento de estoque": {
      "def": "RESERVA, CONSUMO ou LIBERACAO enviado ao Supplies com idempotencyKey os:{osUuid}:{tipo}:{pecaUuid} (origem EXTERNO); o Supplies também aceita CREDITO e DEBITO",
      "evidencia": "[Mekano-OS-Service-API os-infrastructure/src/main/java/com/fiap/mekano/os/infrastructure/client/SuppliesEstoqueRestAdapter.java:52 @b368afb]"
    },
    "ExecucaoFinalizada": {
      "def": "Evento publicado pelo Execution (outbox → os-inbound.fifo, v1.0) ao solicitar a finalização do reparo; no HEAD a OS o descarta e o Execution não chama finalizar-execucao",
      "evidencia": "[Mekano-Execution-Service-API execution-application/src/main/java/com/fiap/mekano/execution/application/event/ExecucaoFinalizadaPayload.java:31 @45230a7] `EVENT_TYPE = \"ExecucaoFinalizada\"`"
    },
    "Pedido de pagamento": {
      "def": "Agregado do Billing que representa a cobrança por QR dinâmico do Mercado Pago (7 estados; um por orçamento; validade 24h)",
      "evidencia": "[Mekano-Billing-Service-API billing-domain/src/main/java/com/fiap/mekano/billing/domain/model/PedidoPagamento.java:21 @0e34086] `VALIDADE_HORAS = 24`"
    },
    "Pagamento manual": {
      "def": "Pagamento do Billing confirmado por operador com referência externa informada (3 estados); distinto do pedido Mercado Pago",
      "evidencia": "[Mekano-Billing-Service-API billing-rest/src/main/java/com/fiap/mekano/billing/rest/api/PagamentoResource.java:37 @0e34086] `Fluxo manual de pagamento (sem Mercado Pago)`"
    },
    "Gateway fake": {
      "def": "Implementação em memória do gateway de pagamento usada em dev/teste (order FAKE-uuid); padrão fora de produção",
      "evidencia": "[Mekano-Billing-Service-API billing-infrastructure/src/main/java/com/fiap/mekano/billing/infrastructure/mercadopago/FakeMercadoPagoGateway.java:26 @0e34086] `String orderId = \"FAKE-\" + UUID.randomUUID();`"
    },
    "Sincronizar pedido": {
      "def": "Consulta o Mercado Pago pelo id da order e traduz o status para o pedido local (disparada por webhook ou por endpoint)",
      "evidencia": "[Mekano-Billing-Service-API billing-application/src/main/java/com/fiap/mekano/billing/application/service/pedidopagamento/PedidoPagamentoService.java:144 @0e34086] `PedidoMercadoPago resposta = gateway.consultarPedido(pedido.getMercadoPagoOrderId());`"
    },
    "PagamentoConfirmado (contrato)": {
      "def": "Evento esperado pela OS em os-inbound.fifo; o Billing grava PagamentoConfirmadoEvent no outbox com contrato divergente e sem relay",
      "evidencia": "[Mekano-Billing-Service-API billing-infrastructure/src/main/java/com/fiap/mekano/billing/infrastructure/mapper/OutboxEventEntityMapper.java:25 @0e34086] `entity.eventType = PagamentoConfirmadoEvent.class.getSimpleName();`"
    },
    "billing-os-events.fifo": {
      "def": "Fila SQS FIFO do Billing assinada no tópico os-events.fifo (filtro DiagnosticoFinalizado), DLQ após 5 recebimentos; sem consumidor no código",
      "evidencia": "[Mekano-Billing-Service-API terraform/app/messaging.tf:14 @0e34086] `resource \"aws_sqs_queue\" \"billing_os_events\" {`"
    },
    "Execução (agregado)": {
      "def": "Raiz do Execution: uma linha por OS com status operacional, fase, prioridade, mecânico e carimbos; histórico imutável em execucao_eventos",
      "evidencia": "[Mekano-Execution-Service-API execution-domain/src/main/java/com/fiap/mekano/execution/domain/model/Execucao.java:29 @45230a7] `public class Execucao {`"
    },
    "Fila de execução": {
      "def": "Itens em AGUARDANDO_DIAGNOSTICO ou AGUARDANDO_REPARO, ordenados por prioridade (0 = mais urgente), entrada e id; posição calculada na leitura",
      "evidencia": "[Mekano-Execution-Service-API execution-infrastructure/src/main/java/com/fiap/mekano/execution/infrastructure/repository/ExecucaoRepositoryAdapter.java:32 @45230a7] `order by e.prioridade asc, e.entrouEm asc, e.id asc`"
    },
    "Prioridade de execução": {
      "def": "Inteiro de 0 a 9 (padrão 5; menor = mais urgente), ajustado manualmente por PATCH",
      "evidencia": "[Mekano-Execution-Service-API execution-domain/src/main/java/com/fiap/mekano/execution/domain/valueobject/PrioridadeExecucao.java:25 @45230a7] `PADRAO = 5`"
    },
    "Status operacional": {
      "def": "Estado da execução (10 valores) distinto do StatusOS: inclui PAUSADA, FINALIZACAO_SOLICITADA e FALHA_FINALIZACAO",
      "evidencia": "[Mekano-Execution-Service-API execution-domain/src/main/java/com/fiap/mekano/execution/domain/model/StatusExecucao.java:9 @45230a7] `public enum StatusExecucao {`"
    },
    "Pausa": {
      "def": "Subestado local PAUSADA com motivo e status anterior; o OS não conhece a pausa",
      "evidencia": "[Mekano-Execution-Service-API execution-domain/src/main/java/com/fiap/mekano/execution/domain/model/Execucao.java:485 @45230a7] `if (status != StatusExecucao.EM_DIAGNOSTICO && status != StatusExecucao.EM_REPARO) {`"
    },
    "Finalização assíncrona": {
      "def": "POST finalizar → FINALIZACAO_SOLICITADA + outbox (202); job de 10 min confirma pelo /status do OS ou marca FALHA_FINALIZACAO; reprocessar-finalizacao reenvia o mesmo eventId",
      "evidencia": "[Mekano-Execution-Service-API execution-application/src/main/java/com/fiap/mekano/execution/application/service/FinalizacaoMonitorService.java:123 @45230a7] `if (!status.estaEm(\"FINALIZADA\")) {`"
    },
    "Simular aprovação": {
      "def": "Transição local AGUARDANDO_APROVACAO→AGUARDANDO_REPARO (flag permitir-simulacao; false em prod) sem avisar OS nem Billing",
      "evidencia": "[Mekano-Execution-Service-API execution-application/src/main/java/com/fiap/mekano/execution/application/service/ExecucaoService.java:190 @45230a7] `if (!permitirSimulacao) {`"
    },
    "Mecânico (UUID opaco)": {
      "def": "mecanicoUuid sem cadastro nem validação; obrigatório para iniciar reparo",
      "evidencia": "[Mekano-Execution-Service-API execution-domain/src/main/java/com/fiap/mekano/execution/domain/model/Execucao.java:457 @45230a7] `if (mecanico == null) {`"
    },
    "execution-os-events.fifo": {
      "def": "Fila SQS FIFO de entrada do Execution (assina os-events.fifo com filtro de 5 eventType; DLQ após 5); existe só no script LocalStack",
      "evidencia": "[Mekano-Execution-Service-API scripts/localstack-init.sh:44 @45230a7] `awslocal sqs create-queue --queue-name \"${IN_QUEUE}\"`"
    },
    "Cadastro (Registry)": {
      "def": "Dado-mestre mantido pelo Registry: cliente, veículo, serviço ou peça (catálogo); sem estoque",
      "evidencia": "[Mekano-Registry-Service-API registry-rest/src/main/java/com/fiap/mekano/registry/rest/api/RegistryApplication.java:15 @2305a99]"
    },
    "Exclusão lógica": {
      "def": "DELETE do Registry marca is_active=false e grava deleted_at; consultas por UUID ainda devolvem o registro (isActive=false)",
      "evidencia": "[Mekano-Registry-Service-API registry-infrastructure/src/main/java/com/fiap/mekano/registry/infrastructure/repository/ClienteRepositoryImpl.java:109 @2305a99] `entity.setIsActive(false);`"
    },
    "Lote de peças": {
      "def": "POST /api/v4/internal/pecas/batch: até 100 UUIDs; devolve pecas e naoEncontradas; consumido pelo Supplies",
      "evidencia": "[Mekano-Registry-Service-API registry-rest/src/main/java/com/fiap/mekano/registry/rest/api/PecaBatchResource.java:32 @2305a99] `@Path(\"/internal/pecas\")`"
    },
    "Estoque (Supplies)": {
      "def": "Agregado do Supplies por peça: saldo atual, saldo reservado, estoque mínimo e versão; nasce 0/0/sem mínimo, sob demanda; disponível = atual − reservado",
      "evidencia": "[Mekano-Supplies-Purchase-Request-Service-API supplies-domain/src/main/java/com/fiap/mekano/supplies/domain/model/Estoque.java:65 @1b286b3] `return saldoAtual - saldoReservado;`"
    },
    "Livro-razão de movimentos": {
      "def": "Tabela movimentos_estoque: cada movimento aplicado grava tipo, quantidade, saldos após, origem, referência e chave de idempotência única; só recebe inserções",
      "evidencia": "[Mekano-Supplies-Purchase-Request-Service-API supplies-infrastructure/src/main/resources/db/migration/V4__create_movimentos_estoque.sql:15 @1b286b3] `CONSTRAINT ux_movimentos_estoque_idempotency UNIQUE (idempotency_key),`"
    },
    "Reserva sem saldo": {
      "def": "RESERVA acima do disponível é aceita pelo Supplies (disponível negativo), sem 409 e sem requisição de compra; difere do legado, que abria requisição ORDEM_SERVICO",
      "evidencia": "[Mekano-Supplies-Purchase-Request-Service-API supplies-domain/src/main/java/com/fiap/mekano/supplies/domain/model/Estoque.java:85 @1b286b3] `case RESERVA -> novoSaldoReservado = somar(saldoReservado, quantidade);`"
    },
    "Abaixo do mínimo": {
      "def": "No Supplies: mínimo definido e disponível <= mínimo (legado: disponível < mínimo, mínimo > 0, peça ativa); só consulta, sem requisição automática",
      "evidencia": "[Mekano-Supplies-Purchase-Request-Service-API supplies-domain/src/main/java/com/fiap/mekano/supplies/domain/model/Estoque.java:69 @1b286b3] `disponivel() <= estoqueMinimo`"
    },
    "Estorno de NF": {
      "def": "Cancelar NF ATIVA estorna (DEBITO, origem NF_ENTRADA_CANCELAMENTO) o estoque dos itens na mesma transação; 409 e rollback se faltar saldo; novidade em relação ao legado",
      "evidencia": "[Mekano-Supplies-Purchase-Request-Service-API supplies-application/src/main/java/com/fiap/mekano/supplies/application/service/NfEntradaService.java:103 @1b286b3] `OrigemMovimentoEstoque.NF_ENTRADA_CANCELAMENTO, \"ESTORNO\");`"
    },
    "Estoque sob demanda": {
      "def": "A linha de estoque da peça é criada (zerada) na primeira referência: movimento, GET de saldo ou criação de requisição (obterOuCriar)",
      "evidencia": "[Mekano-Supplies-Purchase-Request-Service-API supplies-infrastructure/src/main/java/com/fiap/mekano/supplies/infrastructure/repository/EstoqueRepositoryImpl.java:57 @1b286b3] `ON CONFLICT (peca_uuid) DO NOTHING`"
    }
  },
  "report_path": "reverse/SharedInfra/REVERSE_REPORT_2026-12-19-1922.md",
  "candidates_path": "reverse/SharedInfra/CANDIDATES.md",
  "coverage_path": "reverse/SharedInfra/COVERAGE.md",
  "unknowns_path": "reverse/SharedInfra/UNKNOWNS.md",
  "reverse_index_path": "reverse/reverse-index.md",
  "per_context": {
    "legado": {
      "candidates_path": "reverse/legado/CANDIDATES.md",
      "coverage_path": "reverse/legado/COVERAGE.md",
      "unknowns_path": "reverse/legado/UNKNOWNS.md",
      "report_glob": "reverse/legado/REVERSE_REPORT_*.md"
    },
    "OS-Service": {
      "candidates_path": "reverse/OS-Service/CANDIDATES.md",
      "coverage_path": "reverse/OS-Service/COVERAGE.md",
      "unknowns_path": "reverse/OS-Service/UNKNOWNS.md",
      "report_glob": "reverse/OS-Service/REVERSE_REPORT_*.md"
    },
    "Billing": {
      "candidates_path": "reverse/Billing/CANDIDATES.md",
      "coverage_path": "reverse/Billing/COVERAGE.md",
      "unknowns_path": "reverse/Billing/UNKNOWNS.md",
      "report_glob": "reverse/Billing/REVERSE_REPORT_*.md"
    },
    "Execution": {
      "candidates_path": "reverse/Execution/CANDIDATES.md",
      "coverage_path": "reverse/Execution/COVERAGE.md",
      "unknowns_path": "reverse/Execution/UNKNOWNS.md",
      "report_glob": "reverse/Execution/REVERSE_REPORT_*.md"
    },
    "Registry": {
      "candidates_path": "reverse/Registry/CANDIDATES.md",
      "coverage_path": "reverse/Registry/COVERAGE.md",
      "unknowns_path": "reverse/Registry/UNKNOWNS.md",
      "report_glob": "reverse/Registry/REVERSE_REPORT_*.md"
    },
    "Supplies": {
      "candidates_path": "reverse/Supplies/CANDIDATES.md",
      "coverage_path": "reverse/Supplies/COVERAGE.md",
      "unknowns_path": "reverse/Supplies/UNKNOWNS.md",
      "report_glob": "reverse/Supplies/REVERSE_REPORT_*.md"
    },
    "Serverless": {
      "candidates_path": "reverse/Serverless/CANDIDATES.md",
      "coverage_path": "reverse/Serverless/COVERAGE.md",
      "unknowns_path": "reverse/Serverless/UNKNOWNS.md",
      "report_glob": "reverse/Serverless/REVERSE_REPORT_*.md"
    },
    "Infra-K8s": {
      "candidates_path": "reverse/Infra-K8s/CANDIDATES.md",
      "coverage_path": "reverse/Infra-K8s/COVERAGE.md",
      "unknowns_path": "reverse/Infra-K8s/UNKNOWNS.md",
      "report_glob": "reverse/Infra-K8s/REVERSE_REPORT_*.md"
    },
    "Infra-Database": {
      "candidates_path": "reverse/Infra-Database/CANDIDATES.md",
      "coverage_path": "reverse/Infra-Database/COVERAGE.md",
      "unknowns_path": "reverse/Infra-Database/UNKNOWNS.md",
      "report_glob": "reverse/Infra-Database/REVERSE_REPORT_*.md"
    },
    "Observability": {
      "candidates_path": "reverse/Observability/CANDIDATES.md",
      "coverage_path": "reverse/Observability/COVERAGE.md",
      "unknowns_path": "reverse/Observability/UNKNOWNS.md",
      "report_glob": "reverse/Observability/REVERSE_REPORT_*.md"
    },
    "SharedInfra": {
      "candidates_path": "reverse/SharedInfra/CANDIDATES.md",
      "coverage_path": "reverse/SharedInfra/COVERAGE.md",
      "unknowns_path": "reverse/SharedInfra/UNKNOWNS.md",
      "report_glob": "reverse/SharedInfra/REVERSE_REPORT_*.md"
    }
  },
  "next_probes": [
    "Serverless:U-SLS-002",
    "Serverless:U-SLS-003",
    "Serverless:U-SLS-004",
    "Serverless:U-SLS-005",
    "Infra-K8s:U-K8S-003",
    "Infra-K8s:U-K8S-005",
    "Observability:U-OBS-002",
    "Observability:U-OBS-003",
    "Observability:U-OBS-005",
    "SharedInfra:U-SHI-001",
    "SharedInfra:U-SHI-005"
  ],
  "notes": "Rodada 4 (BC Execution, Mekano-Execution-Service-API @45230a7 main). Achado central: o Execution publica ExecucaoFinalizada em os-inbound.fifo mas a OS descarta o evento e o Execution não chama finalizar-execucao do OS — a finalização iniciada pelo Execution nunca encerra a OS (sem baixa de peças nem cobrança); reprocessar reutiliza o mesmo eventId já marcado como processado pela OS; sem autenticação; repositório sem Terraform/k8s (só LocalStack); nenhuma interação direta com Billing/Supplies/Registry. Respondidas (evidence-qualified): OS U-OS-003, U-OS-015 (lado Execution), U-EXE-006 e U-EXE-001 parcialmente. Próxima rodada sugerida: Supplies (reserva sem saldo, OS PEND-OS-010) e depois Registry (contrato de clientes/veículos/serviços/peças). Usar reverse-index.md e os UNKNOWNS por BC como roteiro. | Rodada 5 (BC Registry, Mekano-Registry-Service-API @2305a99 main): 42 RN + 15 PEND candidatas pending; 25 endpoints; 4 tabelas; sem eventos; sem autenticação (roles comentadas); só CPF (sem CNPJ); contrato OS e Supplies conferem; exclusão sem guarda de OS ativa (divergência vs legado). | Rodada 6 (BC Supplies, Mekano-Supplies-Purchase-Request-Service-API @1b286b3 main; ÚLTIMO BC): 45 RN + 15 PEND candidatas pending; 13 endpoints; 5 tabelas; 3 agregados; sem eventos/jobs/k8s; sem autenticação (roles comentadas); sem PII persistida. Achados: RESERVA aceita sem saldo (sem 409 e sem requisição de compra — resposta à OS PEND-OS-010); sem requisição automática por mínimo/OS; critério de mínimo <= (legado <); mínimo só pelo seed; duas NFs para a mesma requisição creditam duas vezes; baixa ao iniciar execução prevista na doc mas a OS consome ao finalizar e o Execution não finaliza a OS; COMPRA_APROVADA inalcançável (paridade); contrato OS×Supplies compatível no formato e quebrado no sentido da reserva; lote do Registry confere. contexts_pending vazio: todos os 6 BCs analisados; consolidados em reverse/DIVERGENCIAS_CONSOLIDADO.md e reverse/UNKNOWNS_CONSOLIDADO.md. | Rodada 7 (2026-12-19, 5 BCs de infra e login; leitura estática, repositórios clonados como irmãos, nada executado): Serverless @e1d22b8 (18 RN + 8 PEND; login por CPF, JWT Ed25519 com iss/aud mekano-api, sub=UUID, name, groups=[cliente], 900 s; lê view auth_customer_view com display_name e roles além de UUID/CPF/IS_ACTIVE; view só existe no legado; só emite token de cliente), Infra-K8s @6850983 (13 RN + 5 PEND; infra só do monólito, gateway sem authorizer; arquivado), Infra-Database @0a0abb2 (9 RN + 3 PEND; RDS único do monólito; arquivado), Observability @7ca89b9 (15 RN + 5 PEND; Prometheus/Grafana/Loki em ECS só para o monólito; 5 alertas por e-mail com noDataState OK), SharedInfra @f5e0fc4 develop (15 RN + 6 PEND; base compartilhada com 4 de 8 stacks ativas; sem DynamoDB nem Execution). Nenhum DynamoDB de dados em nenhum dos 5 repositórios. Mekano-DOCS vazio (sem commits). Nenhum RN criado.",
  "last_round_bc": "SharedInfra",
  "glossary_note": "Termos dos BCs OS-Service, Billing, Execution, Registry e Supplies acumulados acima; BCs de infra e login (2026-12-19) usam os termos dos próprios relatórios",
  "next_probes_per_context": {
    "legado": [
      "U-LEG-003",
      "U-LEG-012",
      "U-LEG-013",
      "U-LEG-014"
    ],
    "OS-Service": [
      "U-OS-001",
      "U-OS-004",
      "U-OS-005",
      "U-OS-006"
    ],
    "Billing": [
      "U-BIL-004",
      "U-BIL-005",
      "U-BIL-006",
      "U-BIL-007",
      "U-BIL-008"
    ],
    "Execution": [
      "U-EXE-006",
      "U-EXE-007",
      "U-EXE-008",
      "U-EXE-009",
      "U-EXE-010",
      "U-EXE-011",
      "U-EXE-012",
      "U-EXE-013"
    ],
    "Registry": [
      "U-REG-006",
      "U-REG-007",
      "U-REG-008",
      "U-REG-009",
      "U-REG-010",
      "U-REG-011",
      "U-REG-012",
      "U-REG-013"
    ],
    "Supplies": [
      "U-SUP-007",
      "U-SUP-008",
      "U-SUP-009",
      "U-SUP-010",
      "U-SUP-011",
      "U-SUP-012",
      "U-SUP-013",
      "U-SUP-014",
      "U-SUP-015",
      "U-SUP-016"
    ],
    "Serverless": [
      "U-SLS-002",
      "U-SLS-003",
      "U-SLS-004",
      "U-SLS-005",
      "U-SLS-006",
      "U-SLS-007"
    ],
    "Infra-K8s": [
      "U-K8S-003",
      "U-K8S-004",
      "U-K8S-005"
    ],
    "Infra-Database": [
      "U-DB-003"
    ],
    "Observability": [
      "U-OBS-002",
      "U-OBS-003",
      "U-OBS-004",
      "U-OBS-005"
    ],
    "SharedInfra": [
      "U-SHI-001",
      "U-SHI-002",
      "U-SHI-005"
    ]
  }
}
```
