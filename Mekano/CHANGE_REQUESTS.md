# Change Requests — Mekano

## CR-001 — Falha na cobrança compensa a finalização por evento
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-014 (conciliar com RN-049)
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** a RN-014 mandava reverter a finalização da OS se a cobrança automática falhasse, sem dizer como. Com a Saga coreografada (RN-049), o Billing passa a publicar um evento de falha de cobrança e a OS volta ao status anterior por compensação, sem chamada direta entre serviços. O resultado para o cliente continua o mesmo.
**Justificativa:** promovida da PEND-003 em 19/12/2026. Mantém a RN-014 coerente com a decisão arquitetural da RN-049 (ADR-010).
**Downstreams afetados:** API_CONTRACTS (evento de falha de cobrança), ARCHITECTURE (fluxo de compensação da Saga).
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-002 — Detalhes definidos na tradução técnica
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-011, RN-013, RN-014, RN-020, RN-022, RN-024, RN-028, RN-034, RN-044, RN-046, RN-059
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** respostas às perguntas abertas da tradução técnica: reserva pendente guardada pelo Supplies e recebida por evento (RN-011); status Aguardando execução e prioridade manual na fila (RN-013); falha de cobrança desfaz a baixa de peças e reabre a execução (RN-014); adendo pedido pelo mecânico e gerado pelo Billing (RN-020); pagamento libera a entrega e a cobrança ocorre ao finalizar (RN-022, RN-024); avisos por e-mail enviados pelo Billing (RN-028); correção de CPF ou CNPJ (RN-034); sequência pendente, aprovada e recebida nas compras (RN-044); tokens emitidos fora, administrador herda perfis, perfil financeiro removido e status exige login (RN-046); adendo com prazo de 72h da emissão e cobrança só dos itens novos (RN-059).
**Justificativa:** as RNs deixavam essas escolhas em aberto; sem elas o modelo de dados e os contratos de API dependiam de suposição.
**Downstreams afetados:** DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA.
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-003 — Só pessoa física, aviso por WhatsApp e demais decisões
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-028, RN-030, RN-034, RN-041, RN-043, RN-044, RN-046, RN-058, RN-059
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** o produto trata só pessoa física, sem CNPJ de cliente nem de fornecedor (RN-030, RN-034, RN-041, RN-058; ADR-016). O aviso ao cliente sai por WhatsApp, pela Evolution API, e não por e-mail (RN-028, corrige a CR-002). Recusa de reserva de peça devolve a OS a Aguardando aprovação (RN-043). A requisição aberta ou enviada conta como pendente (RN-044). O administrador herda os perfis, exceto a baixa manual de estoque, e o cliente só consulta as próprias OS (RN-046). A entrega só libera com o orçamento original e todos os adendos aprovados pagos (RN-059).
**Justificativa:** respostas do operador às dúvidas levantadas na atualização dos documentos técnicos.
**Downstreams afetados:** DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA.
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-004 — Recusa de reserva, falha de aviso, formato do telefone e liberação da entrega
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-028, RN-043, RN-046, RN-059, RN-061
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** recusa de reserva refaz o orçamento, tira a OS da fila do Execution e a recria na reaprovação; na recusa de um adendo com a OS em execução, só o adendo volta a pendente (RN-043). Falha no envio do WhatsApp não desfaz o fato de negócio, com registro, novas tentativas e alerta (RN-028). Telefone com 10 ou 11 dígitos, DDD, sem DDI (RN-061). O almoxarife consulta qualquer OS (RN-046). O Billing informa no evento de pagamento se a entrega está liberada (RN-059).
**Justificativa:** respostas do operador às 6 dúvidas levantadas na atualização dos documentos técnicos (CR-003).
**Downstreams afetados:** DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA.
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-005 — Confirmação das premissas dos documentos técnicos
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-003, RN-013, RN-018, RN-020, RN-028, RN-038, RN-043
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** o prazo de 72h do adendo recomeça ao voltar a pendente (RN-043); os itens da OS guardam o orçamento ou adendo de origem (RN-020); a data de entrada na fila é a da recriação (RN-013); reenvio do WhatsApp até 3 vezes, após 1, 5 e 15 minutos (RN-028); o orçamento cancelado e substituído não gera evento para a OS (RN-018); a OS Cancelada pode ser entregue sem liberação de pagamento, pois o cliente pode ter recusado o orçamento (RN-003); não se abre nova solicitação de compra por estoque mínimo havendo uma pendente (RN-038). Também: índice por referência do item da OS no modelo de dados (RN-031, decisão técnica sem RN) e Aguardando execução incluído nos conceitos do §4.
**Justificativa:** respostas do operador às premissas e dúvidas levantadas pelos agentes na geração dos documentos técnicos e das features.
**Downstreams afetados:** DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, ACCEPTANCE_CRITERIA, analysis/ e delivery/ das RNs 003, 013, 018, 020, 028, 031, 038 e 043.
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-006 — Login no escopo, claims do código e observabilidade dos cinco serviços
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-046, RN-056
**Origem:** evolucao
**Impacto visual:** não
**Descrição:** o login por CPF entra no escopo e o Mekano-Serverless é canônico (ADR-017), emitindo também os tokens de equipe e de serviço (RN-046; novas RN-062 e RN-063). Os claims exigidos pelos serviços são os que o código emite. A pilha de observabilidade passa a monitorar os cinco serviços e o repositório de observabilidade entra no produto (RN-056).
**Justificativa:** a engenharia reversa dos repositórios da fase 3 mostrou código de login dentro do produto e uma pilha de observabilidade que só monitorava o monólito. Origem `evolucao`: a necessidade surgiu da inclusão dos novos repositórios, e não de erro de captura.
**Downstreams afetados:** API_CONTRACTS, ARCHITECTURE, SECURITY, DATA_MODEL, ACCEPTANCE_CRITERIA, TRACEABILITY, analysis/ e delivery/ (RN-046, RN-056, RN-062, RN-063).
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-007 — Resolução das PEND-009 a PEND-014 e qualidade nos novos repositórios
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-013, RN-028, RN-050, RN-052, RN-053, RN-062, RN-063
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** equipe com usuário e senha no Registry e serviços com identificador e segredo no Secrets Manager (RN-063); infraestrutura por serviço, com shared-infra e repositórios arquivados só de referência (RN-050, ADR-019); rota do login POST /auth/token e perfis lidos do cadastro (RN-062, ADR-020); 9 é a prioridade mais alta e os estados de finalização ficam fora da fila (RN-013); Evolution API implantada pelo repositório do Billing (RN-028); cobertura de 80% e SonarCloud também no Mekano-Serverless e no repositório de observabilidade (RN-052, RN-053). Sem mudança de RN: o endpoint POST /internal/estoque/movimentos é mantido para uso operacional, sem chamador entre serviços.
**Justificativa:** respostas do operador às pendências abertas pelo reverse e pelo fechamento do DAG.
**Downstreams afetados:** DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA, TEST_STRATEGY, TRACEABILITY, analysis/ e delivery/ das RN-013, 028, 050, 052, 053, 062 e 063.
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-008 — Respostas às dúvidas técnicas do fechamento
> state: approved

**Data:** 19/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-028, RN-050, RN-052, RN-056, RN-062, RN-063 (e a nova RN-064)
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** o perfil do cliente no token é só cliente e não editável (RN-062); o administrador cadastra a equipe, o primeiro administrador vem do seed e o login lê a tabela de usuários da equipe (RN-063); a observabilidade valida a infraestrutura como código no lugar da cobertura de 80% (RN-052); o Grafana ganha senha em segredo, acesso restrito e retenção de 7 dias (RN-056); o banco da Evolution API é um schema próprio no banco do Billing (RN-028); rede e cluster compartilhados, criados pelo repositório da OS (RN-050, ADR-021); novo limite de tentativas de login (RN-064).
**Justificativa:** respostas do operador às dúvidas técnicas levantadas na atualização dos documentos pela CR-007.
**Downstreams afetados:** DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA, TEST_STRATEGY, TRACEABILITY, analysis/ e delivery/ das RN-028, 050, 052, 056, 062, 063 e 064.
**Aprovação:** victor-souza-dev, 19/12/2026.

## CR-009 — Descoberta da rede e do cluster por tags e nomes
> state: approved

**Data:** 20/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-050
**Origem:** evolucao
**Impacto visual:** não
**Descrição:** na implementação da RN-050-13, o operador decidiu que os outros serviços descobrem a rede e o cluster criados pela OS por tags e nomes, sem publicar parâmetros (SSM). Registra também o ambiente único na AWS (ADR-023) e o endpoint público do EKS aberto como risco aceito (ADR-022).
**Justificativa:** respostas do operador durante a implementação em 20/12/2026.
**Downstreams afetados:** ARCHITECTURE (§7 e §9), SECURITY (riscos), TRACEABILITY, analysis/ e delivery/ da RN-050 (tasks 13 a 17).
**Aprovação:** victor-souza-dev, 20/12/2026.

## CR-010 — Estorno manual na compensação e cliente no orçamento manual
> state: approved

**Data:** 20/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-004, RN-016
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** (1) Quando uma OS Em execução é cancelada e o pagamento foi confirmado manualmente, o Billing deve emitir o evento de estorno e gerar alerta para a recepção realizar o estorno manual, em vez de só registrar log (RN-004). (2) Quando o orçamento é criado por requisição manual para uma OS, o Billing obtém o cliente da OS, para o aviso por WhatsApp ser enviado (RN-016, RN-028).
**Justificativa:** achados da revisão do Billing (onda 5) em 20/12/2026, aprovados pelo operador.
**Downstreams afetados:** API_CONTRACTS, ARCHITECTURE, ACCEPTANCE_CRITERIA, TRACEABILITY, analysis/ e delivery/ das RN-004 e RN-016, e o código do Billing.
**Aprovação:** victor-souza-dev, 20/12/2026.

## CR-011 — Login consulta o Registry por API, sem acessar o banco dele
> state: approved

**Data:** 22/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-062, RN-063
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** A função de login deixa de ler o banco do Registry. Ela consulta o cliente por CPF e confere o usuário e a senha da equipe por rotas internas do Registry, autenticada com um token de serviço `service:auth` assinado por ela mesma. A senha da equipe é conferida no Registry, e o hash não sai dele.
**Justificativa:** o enunciado da fase 4 proíbe um serviço acessar diretamente o banco de outro.
**Downstreams afetados:** API_CONTRACTS, SECURITY, ARCHITECTURE, DATA_MODEL, ACCEPTANCE_CRITERIA, código do Registry e do Mekano-Serverless.
**Aprovação:** victor-souza-dev, 22/12/2026.

## CR-012 — Observabilidade dentro do cluster e rastreamento distribuído
> state: approved

**Data:** 22/12/2026
**Solicitante:** victor-souza-dev
**RN afetada:** RN-056
**Origem:** requisito-mal-capturado
**Impacto visual:** não
**Descrição:** A pilha de observabilidade passa a rodar dentro do cluster Kubernetes e ganha rastreamento distribuído: os cinco serviços emitem traces OpenTelemetry, guardados no Grafana Tempo, inclusive através das filas. Traces seguem a retenção de 7 dias.
**Justificativa:** a fase 4 pede monitoramento e tracing no vídeo, e os serviços rodam no EKS.
**Downstreams afetados:** ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA, código dos cinco serviços e do repositório de observabilidade.
**Aprovação:** victor-souza-dev, 22/12/2026.
