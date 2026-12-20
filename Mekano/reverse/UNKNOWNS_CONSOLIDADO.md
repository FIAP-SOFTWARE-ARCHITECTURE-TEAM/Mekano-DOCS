# UNKNOWNS CONSOLIDADO — Mekano (índice de todos os U por BC)

> Índice gerado na rodada final (2026-12-17) a partir de `reverse/<BC>/UNKNOWNS.md`; o ledger de cada BC é a fonte (aqui só ID, pergunta resumida e status). U nunca vira candidata nem fato. Ciclo: `open` → `evidence-qualified` → `resolved` | `obsolete`; toda transição leva owner + data (nesta camada, as respostas qualificadas foram registradas com owner `reverse-agent`). Nenhum U foi `resolved`: resolver exige decisão do operador (P-12). U herdados ("[Herdada: …]") aparecem no BC onde foram respondidos e no BC de origem.

## Resumo
| BC | Total U | open | evidence-qualified | resolved | obsolete | Ledger |
|---|---|---|---|---|---|---|
| legado | 19 | 18 | 1 | 0 | 0 | [legado/UNKNOWNS.md](legado/UNKNOWNS.md) |
| OS-Service | 15 | 9 | 6 | 0 | 0 | [OS-Service/UNKNOWNS.md](OS-Service/UNKNOWNS.md) |
| Billing | 8 | 5 | 3 | 0 | 0 | [Billing/UNKNOWNS.md](Billing/UNKNOWNS.md) |
| Execution | 13 | 8 | 5 | 0 | 0 | [Execution/UNKNOWNS.md](Execution/UNKNOWNS.md) |
| Registry | 13 | 8 | 5 | 0 | 0 | [Registry/UNKNOWNS.md](Registry/UNKNOWNS.md) |
| Supplies | 16 | 10 | 6 | 0 | 0 | [Supplies/UNKNOWNS.md](Supplies/UNKNOWNS.md) |
| Serverless | 7 | 6 | 1 | 0 | 0 | [Serverless/UNKNOWNS.md](Serverless/UNKNOWNS.md) |
| Infra-K8s | 5 | 3 | 2 | 0 | 0 | [Infra-K8s/UNKNOWNS.md](Infra-K8s/UNKNOWNS.md) |
| Infra-Database | 3 | 1 | 2 | 0 | 0 | [Infra-Database/UNKNOWNS.md](Infra-Database/UNKNOWNS.md) |
| Observability | 5 | 4 | 1 | 0 | 0 | [Observability/UNKNOWNS.md](Observability/UNKNOWNS.md) |
| SharedInfra | 5 | 3 | 2 | 0 | 0 | [SharedInfra/UNKNOWNS.md](SharedInfra/UNKNOWNS.md) |
| **Total (11 BCs)** | 109 | 75 | 34 | 0 | 0 | — |

## legado (Mekano-API @ 96d66e5) — [UNKNOWNS](legado/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-LEG-001 | O estado CANCELADA é terminal ou pode seguir para ENTREGUE? O código permite CANCELADA→ENTREGUE (devolução), mas o comentário do enum diz que é terminal; o javadoc da… | open | — | 2026-12-17 |
| U-LEG-002 | O pagamento simulado (mock de 2s + referência MOCK-) é o comportamento final esperado do legado, ou há integração real com Mercado Pago fora deste repo? Não há nenhuma… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-LEG-003 | Como o cliente se autentica por CPF e recebe JWT? O monólito só expõe a view auth_customer_view; o login do monólito é e-mail/senha para staff. O componente… | open | — | 2026-12-17 |
| U-LEG-004 | Existe emissão de nota fiscal (saída) no legado? O código só tem NF de ENTRADA (compra). Mensagens de CNPJ do fornecedor existem em messages.properties mas não são… | open | — | 2026-12-17 |
| U-LEG-005 | Quem baixa o saldo "físico" fora da execução? PecaService.debitarSaldo (que dispararia o evento de estoque mínimo) não é chamado por nenhum fluxo de produção; só a baixa… | open | — | 2026-12-17 |
| U-LEG-006 | O veículo informado na OS precisa pertencer ao cliente da OS? Não há checagem em OrdemDeServicoService.create/update (só existência e atividade). | open | — | 2026-12-17 |
| U-LEG-007 | A trilha de auditoria da OS deveria registrar o usuário autor? A maioria das chamadas publica a ação com usuarioEmail nulo (só job e listeners usam "sistema"). | open | — | 2026-12-17 |
| U-LEG-008 | A exclusão de peça deve também bloquear OS em AGUARDANDO_EXECUCAO (peça já reservada)? A checagem lista só AGUARDANDO_APROVACAO e EM_EXECUCAO; o mesmo vale para exclusão… | open | — | 2026-12-17 |
| U-LEG-009 | O perfil almoxarife deveria operar requisições de compra/NF/estoque? Existe no enum e na tabela de perfis, mas nenhum endpoint o autoriza; requisições são… | open | — | 2026-12-17 |
| U-LEG-010 | O cancelamento da OS deve mesmo notificar o cliente com a mensagem de "retirada do veículo"? O observer reaproveita notificarRetirada de propósito (documentado), mas o… | open | — | 2026-12-17 |
| U-LEG-011 | As migrations de demonstração (db/seed, V900) e o seed do admin rodam também em produção? O Flyway tem locations com db/seed em todos os perfis, migrate/repair no… | open | — | 2026-12-17 |
| U-LEG-012 | O arquivo terraform/.infra-action está com destroy neste HEAD: o próximo push em main destruiria a infra (com aprovação do ambiente production). É estado intencional… | open | — | 2026-12-17 |
| U-LEG-013 | Onde vive o banco/infra descrito no cabeçalho do CD (repos Mekano-Infrastructure-K8s e Mekano-Infrastructure-Database)? O Terraform deste repo já provisiona VPC, EKS e… | open | — | 2026-12-17 |
| U-LEG-014 | O estado COMPRA_APROVADA da requisição é usado? marcarComoComprada existe no serviço mas não tem endpoint, e a factory criarParaOrcamento (que nasce COMPRA_APROVADA) não… | open | — | 2026-12-17 |
| U-LEG-015 | Existem "adendos de orçamento" (novos problemas durante a execução), previstos no charter? Não há entidade/endpoint de adendo no monólito; o orçamento é único por OS e… | open | — | 2026-12-17 |
| U-LEG-016 | O que acontece se a geração automática de cobrança falhar? O listener de OSFinalizadaEvent roda síncrono, na mesma transação de finalizarExecucao: uma falha reverteria a… | open | — | 2026-12-17 |
| U-LEG-017 | O cliente é identificado só por CPF no legado (coluna VARCHAR(11)); o charter cita CPF/CNPJ. CNPJ de cliente deve entrar como requisito novo? | open | — | 2026-12-17 |
| U-LEG-018 | Eventos publicados sem nenhum consumidor (OrdemDeServicoCriadaEvent, ClienteCriadoEvent, VeiculoCriadoEvent, CobrancaGeradaEvent) e eventos declarados nunca publicados… | open | — | 2026-12-17 |
| U-LEG-019 | O cancelamento automático por SLA (job de 12h) não publica OSCanceladaEvent, então o cliente não é notificado por WhatsApp (só cancelamento manual e reprovação… | open | — | 2026-12-17 |

## OS-Service (Mekano-OS-Service-API @ b368afb) — [UNKNOWNS](OS-Service/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-OS-001 | Os @RolesAllowed comentados são intencionais (autorização delegada a gateway/ingress) ou temporários? O ingress não define autenticação própria e a documentação do… | open | — | 2026-12-17 |
| U-OS-002 | Quem emite OrcamentoAprovado, OrcamentoReprovado e OrcamentoExpirado (inclui o SLA de 72h do legado) e quem consome DiagnosticoFinalizado? A OS não tem SLA nem job de… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-OS-003 | Como e quando o consumo de ExecucaoFinalizada será implementado (ajuste A1, documentado e não implementado no HEAD develop)? Hoje o evento do Execution é descartado e a… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-OS-004 | Tokens JWT de cliente (login por CPF, Lambda da fase 3) são aceitos por este serviço? Claims, grupos e papéis esperados não aparecem no código (só chave pública e… | open | — | 2026-12-17 |
| U-OS-005 | As chamadas ao Supplies feitas a partir do consumidor SQS (aprovação de orçamento) não têm requisição HTTP de origem: o header Authorization não é propagado. O endpoint… | open | — | 2026-12-17 |
| U-OS-006 | O cache Caffeine de OS (30s) é local por pod e só é invalidado no pod que grava; leituras em outras réplicas (inclusive /status público usado pelo Execution) podem ficar… | open | — | 2026-12-17 |
| U-OS-007 | Fuso horário: os carimbos usam LocalDateTime.now() do JVM enquanto o Jackson usa America/Sao_Paulo; o Deployment não define TZ. Métricas de tempo médio e occurredAt dos… | open | — | 2026-12-17 |
| U-OS-008 | Os consumidores de WhatsApp e Auditoria citados nos Javadocs não existem entre os repositórios do produto: o aviso ao cliente (Evolution API no legado) e a trilha de… | open | — | 2026-12-17 |
| U-OS-009 | Como os dados de OS do legado (inclui StatusPagamento e orçamento embutido) serão migrados para o schema V1 deste serviço (que não tem coluna de pagamento)? O plano cita… | open | — | 2026-12-17 |
| U-OS-010 | A descrição do diagnóstico só existe no evento DiagnosticoFinalizado e na observação de OsTransitioned; ela precisa ser persistida na OS ou o Orçamento é a fonte única? | open | — | 2026-12-17 |
| U-OS-011 | O nome de quem retirou o veículo (recebidoPor, PII) trafega no tópico SNS (OSEntregue e observação de OsTransitioned). Quem retém esses eventos (Auditoria) e por quanto… | open | — | 2026-12-17 |
| U-OS-012 | [Herdada: legado U-LEG-006] O veículo da OS precisa pertencer ao cliente? No microsserviço sim: a consulta ao Registry compara o clienteUuid do veículo com o da OS. | evidence-qualified | reverse-agent | 2026-12-17 |
| U-OS-013 | [Herdada: legado U-LEG-001] CANCELADA é terminal? No status da OS sim (sem saída); a entrega pode chegar a ENTREGUE sem mudar o status CANCELADA. | evidence-qualified | reverse-agent | 2026-12-17 |
| U-OS-014 | [Herdada: legado U-LEG-016] O que acontece se a cobrança falhar? Na OS a finalização não depende do Billing: OSFinalizada é gravada no outbox e publicada depois; a falha de… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-OS-015 | Quem pode enviar mensagens à fila os-inbound.fifo? A OS não tem resource policy nem permissão de envio; o Billing declara sqs:SendMessage para a fila. Falta confirmar o… | evidence-qualified | reverse-agent | 2026-12-17 |

## Billing (Mekano-Billing-Service-API @ 0e34086) — [UNKNOWNS](Billing/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-BIL-001 | [Herdada: OS U-OS-002] Quem emite OrcamentoAprovado, OrcamentoReprovado e OrcamentoExpirado e quem gere o SLA de 72 h? Resposta qualificada: no HEAD ninguém — o Billing só… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-BIL-002 | [Herdada: OS PEND-OS-009] O Billing consome OSFinalizada/OSCancelada para gerar/cancelar a cobrança? Resposta qualificada: não — o filtro SNS só deixa passar… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-BIL-003 | [Herdada: legado U-LEG-002] O pagamento mock do monólito é o comportamento final ou há integração real com Mercado Pago? Resposta qualificada: o Billing tem integração real… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-BIL-004 | Quem cadastra loja e POS no Mercado Pago (o serviço exige MERCADO_PAGO_EXTERNAL_POS_ID de um POS já existente) e registra a URL pública do webhook no painel (a Orders… | open | — | 2026-12-17 |
| U-BIL-005 | O orçamento sem OS (ordemServicoUuid opcional, sem prazo) é um caso de uso real do produto? O pedido de pagamento por QR o rejeita (422) e o fluxo manual aceita. | open | — | 2026-12-17 |
| U-BIL-006 | Quem chama aprovar/reprovar no fluxo do cliente (link, WhatsApp, app) e com que identidade? O Billing não tem autenticação e o legado deixava aprovar/reprovar públicos… | open | — | 2026-12-17 |
| U-BIL-007 | O que o campo erro_mensagem pode conter? Ele guarda o detalhe da resposta de erro do Mercado Pago (até 500 caracteres) e pode incluir dados do pagador (? PII possível,… | open | — | 2026-12-17 |
| U-BIL-008 | [Herdada: legado U-LEG-004] Há emissão de nota fiscal/recibo ou composição de valor (desconto, taxa, imposto) na cobrança? O pedido usa exatamente o total do orçamento, sem… | open | — | 2026-12-17 |

## Execution (Mekano-Execution-Service-API @ 45230a7) — [UNKNOWNS](Execution/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-EXE-001 | [Herdada: OS U-OS-003 / OS PEND-OS-002] A OS descarta ExecucaoFinalizada; como e quando a finalização do Execution chega à OS? Resposta qualificada: o Execution publica… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-EXE-002 | [Herdada: OS U-OS-015] Quem pode enviar à fila os-inbound.fifo? Resposta qualificada: o Execution envia (sendMessage com a URL de OS_INBOUND_QUEUE_URL), mas este… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-EXE-003 | [Herdada: OS U-OS-006] O cache de 30 s do /status do OS (por pod) pode dar leitura defasada ao Execution? Resposta qualificada: o Execution só consulta /status em duas… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-EXE-004 | [Herdada: OS U-OS-001] As roles comentadas do OS são intencionais? Resposta qualificada (lado Execution): o Execution não envia Authorization ao OS e documenta que em… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-EXE-005 | [Herdada: contratos com Billing/Supplies/Registry] O Execution tem algum contrato direto com Billing, Supplies ou Registry? Resposta qualificada: não — o único cliente… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-EXE-006 | No fluxo real, quem finaliza a OS: o mecânico chama POST /execucoes/{osUuid}/finalizar (Execution) ou PUT finalizar-execucao direto no OS? A documentação diz que a UI do… | open | — | 2026-12-17 |
| U-EXE-007 | Onde será provisionada a infraestrutura do Execution (fila execution-os-events.fifo, assinatura no tópico do OS com filtro, DLQs, permissões IAM, Deployment/Ingress/HPA,… | open | — | 2026-12-17 |
| U-EXE-008 | Quem emite a identidade do mecânico e o token de serviço Execution→OS? A documentação afirma que não há emissor de token de serviço no ecossistema e que mecanicoUuid é… | open | — | 2026-12-17 |
| U-EXE-009 | Fuso horário: o relógio do Execution é LocalDateTime.now() do JVM e os eventos do OS chegam como LocalDateTime sem offset (com fallback para OffsetDateTime); qual fuso… | open | — | 2026-12-17 |
| U-EXE-010 | PII: descricao_problema (texto livre, até 1000), ultima_observacao e o payload do histórico (descrição do diagnóstico) podem conter dados pessoais do cliente (? PII… | open | — | 2026-12-17 |
| U-EXE-011 | É intencional que OSFinalizada/OsTransitioned(FINALIZADA) seja ignorada quando a execução está em EM_REPARO (OS finalizada fora do Execution)? O mapa de transições não… | open | — | 2026-12-17 |
| U-EXE-012 | Janela de deduplicação do SQS FIFO (5 min): reprocessar-finalizacao reenfileira o MESMO eventId; se o reenvio ocorrer dentro de 5 min do envio anterior, o SQS pode… | open | — | 2026-12-17 |
| U-EXE-013 | Quem define a prioridade de uma OS na fila e com que critério? OrdemDeServicoCriada não traz prioridade (padrão 5), a prioridade automática por SLA foi descartada e o… | open | — | 2026-12-17 |

## Registry (Mekano-Registry-Service-API @ 2305a99) — [UNKNOWNS](Registry/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-REG-001 | [Herdada: legado U-LEG-017] O charter cita CPF/CNPJ para cliente; CNPJ entra no Registry? Resposta qualificada: no HEAD o Registry só aceita CPF de 11 dígitos (coluna, DTO e… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-REG-002 | [Herdada: OS U-OS-001] As roles comentadas são intencionais? Resposta qualificada (lado Registry): sim, são declaradas como "fora do escopo" nesta fase, com TODO para… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-REG-003 | [Herdada: legado U-LEG-006 / OS U-OS-012] O veículo da OS precisa pertencer ao cliente da OS? Resposta qualificada (lado Registry): o Registry fornece o vínculo (clienteUuid… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-REG-004 | Os cadastros do monólito (clientes, veículos, serviços, peças) serão migrados para o Registry? Resposta qualificada: a decisão registrada é "não há dados a migrar;… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-REG-005 | A alteração de preço no catálogo afeta OS/orçamentos já criados? Resposta qualificada: a OS copia descrição e valor no momento da inclusão do item (snapshot) e o… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-REG-006 | O seed de demonstração (V5) é executado também no banco de produção do RDS? A migration está no diretório padrão e o Flyway migra no startup, sem separação por perfil;… | open | — | 2026-12-17 |
| U-REG-007 | Como o pod recebe usuário/senha/URL do banco? A aplicação lê variáveis REGISTRY_DB_*; o Terraform só concede leitura do segredo; não há cliente do Secrets Manager no… | open | — | 2026-12-17 |
| U-REG-008 | Os manifestos Kubernetes (Deployment, Service, ServiceAccount mekano-registry-service) vivem em outro repositório (o legado cita Mekano-Infrastructure-K8s)? Não há… | open | — | 2026-12-17 |
| U-REG-009 | Qual é a URL de rede do Registry vista pela OS e pelo Supplies em produção (REGISTRY_URL)? O padrão da OS é localhost:8081 e o Registry não declara Service/Ingress. | open | — | 2026-12-17 |
| U-REG-010 | Existe teste de contrato que proteja o que a OS lê do Registry? A OS testa contra um stub local (porta 18081) e o Registry tem testes de recurso próprios, mas nada cruza… | open | — | 2026-12-17 |
| U-REG-011 | Um veículo pode mudar de dono? Cliente e placa são imutáveis e a placa é única entre ativos; não há endpoint de transferência — o fluxo seria inativar e recadastrar. | open | — | 2026-12-17 |
| U-REG-012 | O Swagger UI e o OpenAPI ficam publicados em produção? A configuração os inclui sempre (always-include); decisão de exposição não está documentada. | open | — | 2026-12-17 |
| U-REG-013 | Quem consulta cliente por CPF na fase 3 (Lambda de autenticação por CPF, fora de escopo)? O Registry não expõe busca por CPF (só a porta interna findByCpf). | open | — | 2026-12-17 |

## Supplies (Mekano-Supplies-Purchase-Request-Service-API @ 1b286b3) — [UNKNOWNS](Supplies/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-SUP-001 | [Herdada: OS U-OS-005] O endpoint interno do Supplies exige autenticação (a OS chama pelo consumidor SQS, sem Authorization)? Resposta qualificada: não — nenhum endpoint… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-SUP-002 | [Herdada: OS PEND-OS-010] O que o Supplies faz diante de reserva sem saldo? Resposta qualificada: aceita (201), sem 409 e sem requisição de compra; o disponível fica… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-SUP-003 | [Herdada: Registry — lote de peças] O contrato do lote que o Supplies consome confere com o que o Registry oferece? Resposta qualificada: sim nos dois lados (caminho,… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-SUP-004 | [Herdada: legado U-LEG-005] Quem baixa o saldo físico fora da execução? Resposta qualificada: o Supplies aceita DEBITO (e origem AJUSTE) por API, mas nenhum serviço do… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-SUP-005 | [Herdada: legado U-LEG-014] O estado COMPRA_APROVADA da requisição é usado? Resposta qualificada: no Supplies também não há transição que o produza (só o aceita no receber e… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-SUP-006 | [Herdada: legado U-LEG-009] O perfil almoxarife deveria operar requisições/NF/estoque? Resposta qualificada: as roles propostas do Supplies (comentadas) são admin/financeiro… | evidence-qualified | reverse-agent | 2026-12-17 |
| U-SUP-007 | [Herdada: Registry U-REG-009] Qual é a URL do Registry vista pelo Supplies em produção? O padrão é localhost:8081 e não há Service/Ingress nem manifesto neste repositório. | open | — | 2026-12-17 |
| U-SUP-008 | [Herdada: Registry U-REG-006] O seed V6 (peças de demonstração com saldo 10 e 5) roda também no RDS de produção? O Flyway migra no startup sem separação por perfil. | open | — | 2026-12-17 |
| U-SUP-009 | [Herdada: Registry U-REG-007] Como o pod recebe usuário/senha/URL do banco? A aplicação lê SUPPLIES_DB_*; o Terraform só concede ao ServiceAccount a leitura do segredo; não… | open | — | 2026-12-17 |
| U-SUP-010 | [Herdada: Registry U-REG-008] Onde ficam os manifestos Kubernetes (ServiceAccount mekano-supplies-service, Deployment, Service/Ingress) e o pipeline que constrói e publica a… | open | — | 2026-12-17 |
| U-SUP-011 | [Herdada: Registry U-REG-012] O Swagger UI/OpenAPI ficam publicados em produção? A configuração os inclui sempre. | open | — | 2026-12-17 |
| U-SUP-012 | [Herdada: Registry U-REG-010] Existe teste de contrato que proteja o que a OS envia ao Supplies? O Supplies tem WireMock do Registry e roda Newman no CI com o Registry no… | open | — | 2026-12-17 |
| U-SUP-013 | O campo livre observacao da requisição (até 255) e o motivo de cancelamento da NF (até 255) podem conter dado pessoal? (? PII possível, não verificado); não há outro… | open | — | 2026-12-17 |
| U-SUP-014 | Quem define o estoque mínimo, faz ajustes de inventário (origem AJUSTE) e opera a reposição? Não há endpoint, tela nem job para isso e o legado tinha o mínimo no… | open | — | 2026-12-17 |
| U-SUP-015 | Fuso horário: carimbos usam LocalDateTime.now() do JVM sem TZ explícito (created_at/updated_at TIMESTAMP sem zona); qual fuso vale? | open | — | 2026-12-17 |
| U-SUP-016 | Quem consome GET /internal/estoque/abaixo-minimo? A documentação cita OS/Alerta, mas o cliente REST da OS só tem o movimento e o monólito tinha o alerta para… | open | — | 2026-12-17 |

## Próximas sondas (U abertos que dependem de decisão ou de repositório fora do escopo)
- Segurança/acesso (todos os BCs): OS U-OS-001, U-OS-004, U-OS-005; Execution U-EXE-008; Billing U-BIL-006; Registry (roles comentadas); Supplies PEND-SUP-009 — modelo de autenticação serviço-a-serviço inexistente.
- Infra de entrega: Execution U-EXE-007; Registry U-REG-007…U-REG-009; Supplies U-SUP-007…U-SUP-011; legado U-LEG-012, U-LEG-013 — onde vivem k8s, CD, filas e credenciais (Fase 3 fora de escopo, charter §9).
- Fluxo ponta a ponta: OS PEND-OS-002/PEND-OS-009, Billing U-BIL-001, Execution U-EXE-006 e Supplies PEND-SUP-001/PEND-SUP-010 (ver DIVERGENCIAS_CONSOLIDADO.md, seção C).
- Conformidade (gm-compliance): OS U-OS-011, Billing U-BIL-007, Execution U-EXE-010, Supplies U-SUP-013 e Registry PEND-REG-012 (PII em texto livre/eventos) — apenas sinalizado.

## Rodada 2026-12-19 — BCs de infraestrutura e login serverless
> Índice gerado a partir de `reverse/<BC>/UNKNOWNS.md` (fonte). Respostas qualificadas (`evidence-qualified`) registradas com owner `reverse-agent`; nenhum U foi `resolved`. U herdados citam o U de origem (ex.: legado U-LEG-003 foi respondido de forma qualificada por U-SLS-001; o ledger do BC de origem não foi alterado).

### Serverless (Mekano-Serverless @ e1d22b8) — [UNKNOWNS](Serverless/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-SLS-001 | [Herdada: U-LEG-003] Como o cliente se autentica por CPF e que JWT recebe? CPF validado, view lida, JWT Ed25519 com claims `iss`/`aud` `mekano-api`, `sub`, `name`, `groups`, 900 s | evidence-qualified | reverse-agent | 2026-12-19 |
| U-SLS-002 | A chave privada do login corresponde à chave pública de shared-infra e do monólito? | open | — | 2026-12-19 |
| U-SLS-003 | Quem valida o token na borda (authorizer previsto inexistente; gateway K8s sem authorizer)? | open | — | 2026-12-19 |
| U-SLS-004 | O usuário de banco da função é somente leitura e limitado a `clientes`? | open | — | 2026-12-19 |
| U-SLS-005 | A função roda no RDS do monólito ou no banco do Registry (ADR-012)? | open | — | 2026-12-19 |
| U-SLS-006 | Qual role OIDC do deploy existe (`mekano-lambda-auth-...` ou `mekano-serverless-...`)? | open | — | 2026-12-19 |
| U-SLS-007 | RN-052/RN-053 valem para a função (sem JaCoCo/Sonar)? | open | — | 2026-12-19 |

### Infra-K8s (Mekano-Infrastructure-K8s @ 6850983) — [UNKNOWNS](Infra-K8s/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-K8S-001 | [Herdada: U-LEG-013] Onde vive a infra de cluster/banco do legado? Neste repo e no Database; sem peering no Terraform | evidence-qualified | reverse-agent | 2026-12-19 |
| U-K8S-002 | [Herdada: U-REG-008, U-SUP-010, U-EXE-007] Onde ficam os manifestos dos microsserviços? Nem aqui nem em shared-infra | evidence-qualified | reverse-agent | 2026-12-19 |
| U-K8S-003 | VPC de banco `10.30` + peering (README) ou VPC única `10.20` (código)? | open | — | 2026-12-19 |
| U-K8S-004 | O ambiente do cluster está no ar (trava `apply`, repo arquivado)? | open | — | 2026-12-19 |
| U-K8S-005 | `/q/metrics`, `/q/swagger-ui` e `/q/health` do monólito ficam públicos pelo gateway? | open | — | 2026-12-19 |

### Infra-Database (Mekano-Infrastructure-Database @ 0a0abb2) — [UNKNOWNS](Infra-Database/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-DB-001 | RDS em VPC compartilhada `10.20` ou dedicada `10.30` com peering? Código: compartilhada | evidence-qualified | reverse-agent | 2026-12-19 |
| U-DB-002 | [Herdada: U-REG-007, U-SUP-009] Como o pod recebe credenciais do banco? Aqui só usuário mestre e `jdbc_url` | evidence-qualified | reverse-agent | 2026-12-19 |
| U-DB-003 | O RDS `mekano-dev` está no ar? | open | — | 2026-12-19 |

### Observability (Mekano-infrastructure-Observability @ 7ca89b9) — [UNKNOWNS](Observability/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-OBS-001 | [Herdada: ADR-011] A stack central existe e o que cobre? Existe; cobre só o monólito | evidence-qualified | reverse-agent | 2026-12-19 |
| U-OBS-002 | A stack está implantada e recebendo dados? | open | — | 2026-12-19 |
| U-OBS-003 | Os microsserviços emitem logs JSON e correlation id no formato esperado? | open | — | 2026-12-19 |
| U-OBS-004 | Nome da pasta de dashboards: "APPLICATION API" (README) ou "Observability API" (código)? | open | — | 2026-12-19 |
| U-OBS-005 | O agente de métricas do cluster está implantado e o Prometheus aceita `remote_write`? | open | — | 2026-12-19 |

### SharedInfra (mekano-shared-infra @ f5e0fc4, develop) — [UNKNOWNS](SharedInfra/UNKNOWNS.md)
| U | Pergunta (resumo) | Status | Owner | Data |
|---|---|---|---|---|
| U-SHI-001 | Qual branch é a canônica (`develop` 12 commits à frente de `main`)? | open | — | 2026-12-19 |
| U-SHI-002 | As stacks ativas foram aplicadas na conta? | open | — | 2026-12-19 |
| U-SHI-003 | [Herdada: U-REG-008, U-SUP-010] Manifestos e pipeline por serviço: só a base está aqui | evidence-qualified | reverse-agent | 2026-12-19 |
| U-SHI-004 | [Herdada: `specs/ARCHITECTURE.md` §9.2 item 3] Token de serviço: chave pública compartilhada existe; emissor indeterminado | evidence-qualified | reverse-agent | 2026-12-19 |
| U-SHI-005 | K8s e shared-infra colidem se aplicados na mesma conta (VPC e cluster de mesmo nome)? | open | — | 2026-12-19 |

### Próximas sondas desta rodada
- Autenticação e token: U-SLS-002…005 e PEND-SLS-001…006 dependem de decisão do operador (escopo da função, dados lidos, claims, emissor de token de equipe/serviço).
- Infra de entrega: U-SHI-001/002/005, U-K8S-003/004 e PEND-SHI-001…003; Execution continua sem infraestrutura em qualquer repositório.
- Observabilidade: U-OBS-002/003/005 e PEND-OBS-001…005 (alvos dos 5 serviços, DLQ, correlation id).
