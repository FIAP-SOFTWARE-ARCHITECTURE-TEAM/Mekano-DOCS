---
project: Mekano
module: requirements
audience: [technical, business]
status: draft
---

# Mekano — Sistema Integrado de Atendimento e Execução de Serviços

> **Last updated:** 19/12/2026
> **Objective:** registrar as regras de negócio confirmadas do Mekano, a oficina mecânica fictícia do Tech Challenge da pós em Arquitetura de Software (FIAP), a partir da engenharia reversa dos 6 repositórios e das decisões do operador (`meetings/2026-12-18-01..08.md` e `meetings/2026-12-19-01.md`).
> **Origem das regras:** cada RN abaixo é uma decisão explícita do operador (victor-souza-dev). As demais candidatas da engenharia reversa (`reverse/`) continuam `pending` e **não** são RN até confirmação humana.

---

## 1. Escopo

- Ordens de serviço (OS): abertura, orçamento, aprovação, execução, finalização, entrega e cancelamento.
- Orçamento e pagamento, com Mercado Pago.
- Fila de execução e produção.
- Cadastros de clientes, veículos, serviços e peças.
- Estoque, notas fiscais de entrada e requisições de compra.
- Qualidade, segurança e entrega contínua de cada microsserviço.

> Out of scope:
> - Front-end (ADR-006).
> - Migração de dados do monólito (ADR-005).
> - LGPD: os dados são fictícios (ADR-007).

---

## 2. Atores e Permissões

| Papel | Pode | Não pode |
|---|---|---|
| Recepcionista | Abrir OS, cadastrar cliente e veículo, cancelar OS antes de Finalizada, entregar o veículo | Cancelar OS Finalizada |
| Mecânico | Executar serviços, cancelar OS antes de Finalizada | Finalizar a OS diretamente na OS (a Execução finaliza) |
| Almoxarife | Gerenciar peças, estoque, baixas manuais e requisições de compra | — |
| Administrador | Corrigir o CPF de um cliente, aprovar compras e herdar os perfis de mecânico, recepção e almoxarife (exceto a baixa manual) | — |
| Cliente | Aprovar ou reprovar orçamento, pagar, acompanhar a OS | Cancelar a OS diretamente |
| Sistema | Gerar orçamento, expirar orçamento, baixar estoque, abrir solicitação de compra, emitir eventos | — |

> A matriz exata de permissões por serviço fica em aberto (PEND-006).

---

## 3. Estrutura da Aplicação

O Mekano é um produto composto por cinco microsserviços independentes: OS, Billing (orçamento e pagamento), Execution (fila e execução), Registry (cadastros) e Supplies (estoque e compras). O monólito `Mekano-API` é o legado substituído por eles. Os serviços se comunicam por REST e por eventos.

---

## 4. Conceitos de Domínio

Termos conforme `Linguagem_ubiqua.md` (fonte do curso, em `Downloads\FIAP`).

| Termo | Descrição |
|---|---|
| Ordem de Serviço (OS) | Registro central de um atendimento, com status: Recebida, Em diagnóstico, Aguardando aprovação, Aguardando execução, Em execução, Finalizada, Entregue (e Cancelada). |
| Orçamento | Valor calculado a partir dos serviços e peças e enviado ao cliente para aprovação. |
| Adendo | Novo orçamento emitido quando a manutenção encontra outro problema durante a execução. |
| Peça / Insumo | Componente físico controlado em estoque. |
| Requisição de compra | Pedido de reposição de peças. |
| Nota fiscal (NF) de entrada | Documento que credita o estoque ao receber uma compra. |

---

## 5. Regras de Negócio

<!-- 5. Ordem de serviço -->

## RN-001 — Cancelamento antes de Finalizada
> state: draft

Quando o mecânico ou o recepcionista cancela uma OS que ainda não está Finalizada, incluindo a OS Em execução, o sistema deve marcar a OS como Cancelada. O cliente não cancela a OS diretamente. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 003 (BC legado) em 19/12/2026 — origem: requisito-mal-capturado.

## RN-002 — OS Finalizada não é cancelada
> state: draft

Se a OS está Finalizada, o sistema não deve permitir cancelá-la; ela segue para Entregue. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 003 (BC legado) em 19/12/2026.

## RN-003 — Cancelada pode virar Entregue
> state: draft

Quando o veículo de uma OS Cancelada é devolvido ao cliente, o sistema deve permitir que a OS passe de Cancelada para Entregue, mesmo que o pagamento não tenha sido liberado, porque o cliente pode ter recusado o orçamento e o veículo deve ser devolvido a ele. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-005 em 19/12/2026.

> Promovida do pend. 003 (BC legado) em 19/12/2026.

## RN-004 — Compensação ao cancelar em execução
> state: draft

Quando uma OS Em execução é cancelada, o sistema deve devolver ao estoque as peças reservadas ou consumidas e estornar a cobrança já paga. Se o pagamento foi confirmado manualmente, o Billing deve emitir o evento de estorno e gerar alerta para a recepção realizar o estorno manual (RN-048). _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-010 em 20/12/2026.

> Promovida do pend. 003 (BC legado) em 19/12/2026.

## RN-005 — Veículo pertence ao cliente da OS
> state: draft

Se o veículo informado não pertence ao cliente da OS, o sistema deve recusar a abertura da OS. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 005 (BC legado) em 19/12/2026.

## RN-006 — Autor de cada mudança de status
> state: draft

O sistema deve registrar, a cada mudança de status da OS, quem a fez (usuário e perfil) e quando. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 006 (BC legado) em 19/12/2026.

## RN-007 — Execução finaliza a OS
> state: draft

Quando a Execução conclui o serviço, o sistema deve finalizar a OS pelo evento de finalização. A finalização direta pelo mecânico na OS não existe. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 002 (BC OS-Service) e do pend. 003 (BC Execution) em 19/12/2026.

## RN-008 — Reenvio seguro do evento de finalização
> state: draft

Se o evento de finalização for reenviado, o sistema não deve perdê-lo nem tratá-lo como duplicado. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida dos pend. 001 e pend. 002 (BC Execution) em 19/12/2026.

## RN-009 — Cancelamento encerra a execução
> state: draft

Quando a OS é cancelada, a Execução deve encerrar a execução em andamento dessa OS ao receber o evento de cancelamento. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 012 (BC Execution) em 19/12/2026.

## RN-010 — Falha parcial em peças desfaz itens
> state: draft

Se a reserva ou o consumo de um item de peça falhar, o sistema deve desfazer os itens anteriores já reservados ou consumidos e falhar a operação inteira. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 004 (BC OS-Service) em 19/12/2026.

## RN-011 — Aprovação sem saldo abre solicitação de compra
> state: draft

Quando o cliente aprova um orçamento sem estoque suficiente, o sistema deve manter a aprovação, deixar a reserva pendente e abrir uma solicitação de compra para repor a peça; a reserva pendente fica registrada no Supplies, que a recebe por evento da OS. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 010 (BC OS-Service) em 19/12/2026.

## RN-012 — OS consome orçamento gerado e expõe detalhamento
> state: draft

A OS deve consumir o evento de orçamento gerado e expor o detalhamento da OS, ligando o orçamento à OS. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 008 (BC OS-Service) em 19/12/2026.

## RN-013 — Ordem da fila de execução
> state: draft

A fila de execução deve ordenar as OS por status (Em execução, Aguardando execução, Aguardando aprovação, Em diagnóstico, Recebida) e, dentro de cada status, pela prioridade manual de 0 a 9 (9 é a mais alta) e, em seguida, pela mais antiga (a data de entrada na fila é a da recriação, quando a OS volta à fila depois de uma reaprovação), deixando de fora as OS Finalizadas e Entregues e as OS com finalização solicitada ou com falha de finalização. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Detalhada pela CR-007 em 19/12/2026.

> Detalhada pela CR-005 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 010 (BC Execution) em 19/12/2026.

## RN-014 — Falha na cobrança reverte a finalização
> state: draft

Se a cobrança automática falhar ao finalizar a OS, o Billing deve publicar um evento de falha de cobrança e a OS deve voltar ao status anterior por compensação, sem chamada direta entre os serviços; ao voltar a OS, a baixa de peças feita na finalização deve ser desfeita e a execução deve voltar a Em reparo. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 011 (BC legado) em 19/12/2026. Redação alterada pela CR-001 em 19/12/2026 (compensação por evento, conforme RN-049).

## RN-015 — Aprovação simulada só em desenvolvimento
> state: draft

Enquanto o ambiente for de desenvolvimento ou teste local, a aprovação simulada pode avançar a execução; em qualquer outro ambiente, inclusive na demonstração, ela deve estar desligada. _(confirmada pelo operador em 18/12/2026; padrão state)_

> Promovida do pend. 005 (BC Execution) em 19/12/2026.


## RN-057 — Pausa da execução é interna
> state: draft

A pausa e a retomada da execução devem ser controladas somente pelo serviço de Execução, sem eventos para a OS, e o tempo médio de execução deve incluir o tempo pausado. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Promovida do PEND-001 em 19/12/2026 — origem: requisito-mal-capturado.

<!-- 5. Orçamento e pagamento -->

## RN-016 — Orçamento gerado a partir do diagnóstico
> state: draft

Quando o diagnóstico é finalizado, o Billing deve gerar o orçamento com os serviços e peças do diagnóstico e seus valores unitários. Quando o orçamento é criado por requisição manual para uma OS, o Billing deve obter o cliente da OS, para que o aviso ao cliente (RN-028) seja enviado. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-010 em 20/12/2026.

> Promovida do pend. 002 (BC Billing) em 19/12/2026.

## RN-017 — Expiração do orçamento em 72 horas
> state: draft

Enquanto o orçamento não for aprovado em 72 horas, o Billing deve expirá-lo e emitir o evento de expiração; a OS é então cancelada e o cliente avisado. _(confirmada pelo operador em 18/12/2026; padrão state)_

> Promovida do pend. 013 (BC legado) e do pend. 006 (BC Billing) em 19/12/2026.

## RN-018 — Um orçamento vigente por OS
> state: draft

Se a OS informada não existe, ou já possui orçamento vigente, o sistema não deve criar novo orçamento. Um novo só nasce se o anterior foi reprovado ou expirado, ou se for um adendo aprovado. Quando o orçamento é substituído por recusa de reserva (RN-043), o anterior fica cancelado e o novo nasce no lugar, sem evento de cancelamento para a OS. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Detalhada pela CR-005 em 19/12/2026.

> Promovida do pend. 013 (BC Billing) em 19/12/2026.

## RN-019 — Motivo opcional na reprovação
> state: draft

Quando o cliente reprova um orçamento, ele pode informar um motivo, que não é obrigatório e segue no evento para a OS. _(confirmada pelo operador em 18/12/2026; padrão optional)_

> Promovida do pend. 010 (BC Billing) em 19/12/2026.

## RN-020 — Adendos de orçamento
> state: draft

Quando a manutenção encontra um novo problema durante a execução, o sistema deve permitir ao mecânico pedir um adendo de orçamento, que o Billing gera; se o cliente aprovar, a OS é atualizada com o novo escopo; se recusar, o item adicional é descartado e a OS segue com o escopo original. Os itens da OS devem guardar o orçamento ou adendo de origem, e a OS retira os itens de um adendo recusado. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-005 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 012 (BC legado) em 19/12/2026. Prazo e efeito na cobrança: pend. 005.

## RN-021 — Valor unitário maior que zero
> state: draft

Todo item de orçamento, peça e serviço do catálogo deve ter valor unitário maior que zero. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 012 (BC Billing) e do pend. 010 (BC Registry) em 19/12/2026.

## RN-022 — Pagamento aprovado libera a OS
> state: draft

Quando o Mercado Pago informa o pagamento como aprovado, o Billing deve registrar o pagamento e a OS deve liberar a entrega. O status "em análise" não libera a OS. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 001 (BC legado) em 19/12/2026. O mock de pagamento do monólito é descartado.

## RN-023 — Pagamento duplicado é estornado
> state: draft

Se o mesmo orçamento receber mais de um pagamento, o sistema deve estornar o excedente e contar um único pagamento válido, nos dois caminhos (manual e QR). _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 001 (BC legado) e do pend. 009 (BC Billing) em 19/12/2026.

## RN-024 — Pagamento recusado ou expirado
> state: draft

Se o pagamento for recusado ou expirar, o sistema deve manter a entrega da OS bloqueada, aguardando pagamento (sem criar status novo na OS), permitir nova cobrança e avisar a recepção. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 001 (BC legado) em 19/12/2026.

## RN-025 — Novo pedido de pagamento
> state: draft

Quando um pedido de pagamento expira ou é cancelado, o sistema deve permitir gerar um novo pedido de pagamento para o mesmo orçamento aprovado. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 015 (BC Billing) em 19/12/2026.

## RN-026 — Estorno bloqueia a entrega
> state: draft

Quando um pagamento é estornado, o Billing deve emitir um evento; se o veículo ainda não foi entregue, a entrega volta a ficar bloqueada até novo pagamento. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 014 (BC Billing) em 19/12/2026.

## RN-027 — Webhook exige assinatura válida
> state: draft

Se o aviso do Mercado Pago não trouxer assinatura válida, o Billing deve recusá-lo. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 008 (BC Billing) em 19/12/2026.

## RN-028 — Avisos ao cliente
> state: draft

Quando o orçamento é gerado, aprovado ou expira, ou quando o pagamento é confirmado, o sistema deve avisar o cliente por WhatsApp, pela Evolution API, enviado pelo Billing. Se o envio falhar, o fato de negócio não deve ser desfeito: o Billing deve registrar o aviso, tentar reenviar até 3 vezes, após 1, 5 e 15 minutos, e, persistindo a falha, gerar alerta (RN-048). A Evolution API deve ser implantada pelo repositório do Billing, com a instância mekano, a chave em segredo e um schema próprio no banco do Billing. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-008 em 19/12/2026.

> Alterada pela CR-011 em 22/12/2026: o cliente é consultado pela **API interna do Registry**, autenticada com o token de serviço `service:auth` (CR-011, ADR-025), sem acesso ao banco do Registry.

> Detalhada pela CR-007 em 19/12/2026.

> Detalhada pela CR-005 em 19/12/2026.

> Detalhada pela CR-004 em 19/12/2026.

> Detalhada pela CR-003 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 016 (BC Billing) em 19/12/2026.

## RN-029 — Eventos entre Billing e OS
> state: draft

O Billing deve emitir os eventos de orçamento aprovado, reprovado e expirado e o de pagamento confirmado, no formato que a OS entende, e reagir ao diagnóstico finalizado e aos eventos de OS finalizada e cancelada. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida dos pend. 001, 003, 004 e 005 (BC Billing) e do pend. 009 (BC OS-Service) em 19/12/2026.


## RN-059 — Prazo e cobrança dos adendos
> state: draft

O adendo de orçamento deve ter prazo de aprovação de 72 horas contadas da emissão do adendo, como na RN-017, e deve trazer apenas os itens adicionais e, quando aprovado, deve gerar uma cobrança do valor do adendo, sem alterar a cobrança já paga; a entrega só deve ser liberada quando o orçamento original e todos os adendos aprovados estiverem pagos; o Billing deve informar no evento de pagamento confirmado se a entrega está liberada, e a OS apenas aplica essa informação. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Detalhada pela CR-004 em 19/12/2026.

> Detalhada pela CR-003 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida da PEND-005 em 19/12/2026 — origem: requisito-mal-capturado.

<!-- 5. Cadastros -->

## RN-030 — Cliente pessoa física
> state: draft

O cliente deve ser pessoa física, identificada por CPF; o sistema não trata cliente pessoa jurídica (CNPJ). _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Detalhada pela CR-003 em 19/12/2026.

> Promovida do pend. 012 (BC legado) em 19/12/2026. Validação e unicidade: pend. 004.

## RN-031 — Exclusão bloqueada com OS não encerrada
> state: draft

Se o cliente ou a peça tem OS que não esteja Entregue ou Cancelada, o Registry deve recusar a exclusão (409), consultando a OS antes de excluir. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 007 (BC legado) e do pend. 003 (BC Registry) em 19/12/2026.

## RN-032 — Inativação em cascata
> state: draft

Quando um cliente é inativado, o sistema deve inativar seus veículos; um veículo só pode ser reativado se o cliente estiver ativo. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 004 (BC Registry) em 19/12/2026.

## RN-033 — Consulta de registro inativo
> state: draft

A consulta por identificador deve devolver o registro inativo com o indicador de inativo, e quem consome decide o que fazer. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 005 (BC Registry) em 19/12/2026.

## RN-034 — Correção de CPF por administrador
> state: draft

Quando um administrador corrige o CPF de um cliente, o sistema deve validar o CPF, garantir unicidade entre clientes ativos e registrar a correção (quem, quando e valor anterior). O usuário comum não altera o CPF. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-003 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 009 (BC Registry) em 19/12/2026.

## RN-035 — Endereço com número e bairro opcionais
> state: draft

O número e o bairro do endereço do cliente são opcionais. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 011 (BC Registry) em 19/12/2026. Diverge do legado.


## RN-058 — CPF válido e único
> state: draft

Se o CPF informado no cadastro de cliente tiver dígitos verificadores inválidos, ou já pertencer a outro cliente ativo, o sistema deve rejeitar o cadastro. _(confirmada pelo operador em 19/12/2026; padrão unwanted)_

> Detalhada pela CR-003 em 19/12/2026.

> Promovida da PEND-004 em 19/12/2026 — origem: requisito-mal-capturado.

## RN-061 — Telefone do cliente para o aviso por WhatsApp
> state: draft

O cadastro de cliente deve exigir o telefone, o Billing deve consultá-lo no Registry para enviar o aviso por WhatsApp da RN-028, e o número da recepção deve ser uma configuração do Billing. O telefone do cliente e o número da recepção devem ter 10 ou 11 dígitos, com DDD e sem DDI, o sistema deve acrescentar o 55 ao enviar, e um número fora desse formato deve ser rejeitado. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Detalhada pela CR-004 em 19/12/2026.

> Origem: pergunta do operador sobre o telefone do aviso, em 19/12/2026 (meetings/2026-12-19-07.md).

<!-- 5. Estoque e compras -->

## RN-036 — Baixa e liberação por eventos da OS
> state: draft

Quando a OS é finalizada, o Supplies deve dar a baixa definitiva das peças; quando a OS é cancelada, deve liberar as reservas. A OS não chama o consumo nem a liberação diretamente. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 005 (BC OS-Service) em 19/12/2026.

## RN-037 — Baixa manual só pelo almoxarife
> state: draft

Somente o almoxarife dá baixa manual no saldo de uma peça. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 004 (BC legado) em 19/12/2026.

## RN-038 — Solicitação de compra abaixo do mínimo
> state: draft

Quando o saldo de uma peça ativa, com estoque mínimo maior que zero, fica abaixo do mínimo, o sistema deve abrir uma solicitação de compra. O almoxarife define e altera o mínimo pela API, e o sistema reavalia a cada movimentação. Enquanto houver solicitação de compra pendente por estoque mínimo para a peça, o sistema não deve abrir outra. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-005 em 19/12/2026.

> Promovida do pend. 004 (BC legado) e do pend. 003 (BC Supplies) em 19/12/2026. Ver pend. 008.

## RN-039 — Perfil almoxarife
> state: draft

O almoxarife gerencia peças, estoque, baixas e solicitações de compra. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Promovida do pend. 008 (BC legado) em 19/12/2026.

## RN-040 — Uma nota fiscal ativa por requisição
> state: draft

Se a requisição de compra já tem uma nota fiscal ativa, o sistema não deve aceitar outra; uma nova só vale depois de cancelar a anterior. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 004 (BC Supplies) em 19/12/2026.

## RN-041 — Conferência da nota fiscal
> state: draft

Se o total da nota fiscal não bater com a soma dos itens (quantidade vezes valor unitário), o sistema deve recusá-la. A nota registra o fornecedor. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Detalhada pela CR-003 em 19/12/2026.

> Promovida do pend. 005 (BC Supplies) em 19/12/2026.

## RN-042 — Cancelar nota fiscal sem saldo negativo
> state: draft

Se o cancelamento de uma nota fiscal deixar o estoque disponível abaixo de zero, o sistema deve recusá-lo (409). _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 006 (BC Supplies) em 19/12/2026.

## RN-043 — Peça validada no Registry
> state: draft

Se a peça não existe ou está inativa no Registry, o Supplies deve recusar movimentos e consultas de estoque dessa peça; quando a recusa ocorrer na reserva pedida por uma OS, a OS deve voltar a Aguardando aprovação, o Billing deve cancelar o orçamento aprovado e gerar um novo (o prazo de 72 horas recomeça) e o Execution deve tirar a OS da fila e recriá-la na reaprovação. Se a recusa vier da reserva de um adendo com a OS Em execução, a OS deve continuar Em execução e só o adendo deve voltar a aguardar aprovação, com o prazo de 72 horas recomeçando. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Detalhada pela CR-005 em 19/12/2026.

> Detalhada pela CR-004 em 19/12/2026.

> Detalhada pela CR-003 em 19/12/2026.

> Promovida do pend. 007 (BC Supplies) em 19/12/2026.

## RN-044 — Requisição de compra pela OS e aprovação
> state: draft

Quando falta peça para uma OS, o sistema deve gerar a requisição de compra pela quantidade faltante, e a compra deve ser aprovada antes de receber a nota fiscal; a requisição passa de pendente a aprovada e, ao registrar a nota fiscal que confere, a recebida; as situações aberta e enviada contam como pendente. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Detalhada pela CR-003 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 008 (BC Supplies) em 19/12/2026. Aprovador: pend. 006.

## RN-045 — Limite de 100 itens por requisição
> state: draft

Se a requisição de compra tiver mais de 100 itens, o sistema deve recusá-la com erro 400 e mensagem clara. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 011 (BC Supplies) em 19/12/2026.


## RN-060 — Administrador aprova compras
> state: draft

Quando houver uma requisição de compra pendente, somente o perfil administrador deve poder aprová-la; o almoxarife cria e acompanha as requisições. _(confirmada pelo operador em 19/12/2026; padrão state)_

> Promovida da PEND-006 em 19/12/2026 — origem: requisito-mal-capturado.

<!-- 5. Segurança e comunicação entre serviços -->

## RN-046 — Autenticação, perfis e token de serviço
> state: draft

Todos os serviços devem exigir autenticação e o perfil correto em cada endpoint, e as chamadas entre serviços devem usar token de serviço. Os tokens são emitidos pela função de login do Mekano-Serverless (ADR-017), que emite os de cliente, de equipe e de serviço, e os serviços apenas os validam. O administrador herda os perfis de mecânico, recepção e almoxarife, exceto a baixa manual de estoque (RN-037). O perfil financeiro deixa de existir e a recepção opera o pagamento manual. A consulta de status da OS também exige autenticação: o cliente consulta apenas as suas OS e a equipe (mecânico, recepção, almoxarife e administrador) consulta qualquer uma. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Detalhada pela CR-006 em 19/12/2026.

> Detalhada pela CR-004 em 19/12/2026.

> Detalhada pela CR-003 em 19/12/2026.

> Detalhada pela CR-002 em 19/12/2026.

> Promovida do pend. 001 (BC OS-Service) e dos pend. 007 (BC Billing), pend. 006 (BC Execution), pend. 001 (BC Registry) e pend. 009 (BC Supplies) em 19/12/2026.

## RN-047 — Mensagem inválida vai à fila de erros
> state: draft

Se uma mensagem for inválida ou incompleta, o sistema deve enviá-la direto à fila de erros, com registro, sem repetir as entregas. _(confirmada pelo operador em 18/12/2026; padrão unwanted)_

> Promovida do pend. 009 (BC Execution) em 19/12/2026.

## RN-048 — Alerta de falha de processamento
> state: draft

Quando o processamento de uma OS falhar de forma definitiva, o sistema deve gerar alerta e métrica visíveis. _(confirmada pelo operador em 18/12/2026; padrão event)_

> Promovida do pend. 008 (BC Execution) em 19/12/2026.

## RN-049 — Saga coreografada
> state: draft

As transações distribuídas devem seguir Saga coreografada por eventos, com compensação por etapa, e a escolha deve ser justificada no README de cada serviço (ADR-010). _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Promovida do PEND-F4-02 em 19/12/2026.

## RN-050 — Infraestrutura e deploy por serviço
> state: draft

Cada microsserviço deve ter repositório, infraestrutura (Terraform), manifestos Kubernetes e pipeline de deploy automático próprios. A rede e o cluster são criados pelo repositório da OS e compartilhados: cada serviço faz o deploy nele, com namespace e banco próprios (ADR-021). Os outros serviços devem descobrir a rede e o cluster por tags e nomes, sem depender de parâmetros publicados. O produto tem um único ambiente na AWS (ADR-023), e o endpoint público do cluster fica aberto como risco aceito (ADR-022). O mekano-shared-infra e os repositórios de infraestrutura arquivados (Mekano-Infrastructure-K8s e Mekano-Infrastructure-Database) servem só de referência e de histórico. _(confirmada pelo operador em 18/12/2026; padrão ubiquitous)_

> Detalhada pela CR-008 em 19/12/2026.

> Detalhada pela CR-007 em 19/12/2026.

> Promovida do pend. 007 (BC Execution), do PEND-F4-06 e dos pend. 015 (BC Supplies) e pend. 008 (BC Registry) em 19/12/2026.

## RN-051 — Banco próprio, SQL e NoSQL
> state: draft

Cada microsserviço deve ter banco próprio, nenhum serviço pode acessar o banco de outro, e o produto deve usar pelo menos um banco relacional e um não relacional: o Execution guarda a fila e o histórico de execução em DynamoDB, e os demais usam PostgreSQL (ADR-009). _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Promovida do PEND-F4-01 em 19/12/2026.


## RN-062 — Login do cliente por CPF e token
> state: draft

Quando o cliente informa um CPF ativo, a função de login do Mekano-Serverless deve emitir, pela rota POST /auth/token, um token JWT assinado (Ed25519), com emissor e público mekano-api, o UUID do cliente como assunto, o nome do cliente, o perfil cliente, valor único e não editável no cadastro, e validade de 15 minutos; se o CPF não existir ou estiver inativo, não deve emitir token. _(confirmada pelo operador em 19/12/2026; padrão event)_

> Detalhada pela CR-008 em 19/12/2026.

> Detalhada pela CR-007 em 19/12/2026.

> Origem: reverse do Mekano-Serverless e decisão do operador em 19/12/2026 (ADR-017, ADR-018; meetings/2026-12-19-10.md).

## RN-063 — Tokens de equipe e de serviço
> state: draft

A função de login do Mekano-Serverless deve emitir também os tokens da equipe (mecânico, recepção, almoxarife e administrador) e os tokens de serviço entre os serviços, com a mesma chave e o mesmo emissor dos tokens de cliente. A equipe deve entrar com usuário e senha cadastrados no Registry, e cada serviço com um identificador e um segredo guardados no Secrets Manager. O administrador deve cadastrar os usuários da equipe, o primeiro administrador nasce do seed (ADR-003), e a função de login confere o usuário e a senha pela **API interna do Registry**, autenticada com o token de serviço `service:auth` (CR-011, ADR-025), sem acessar o banco do Registry. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Detalhada pela CR-008 em 19/12/2026.

> Detalhada pela CR-007 em 19/12/2026.

> Origem: decisão do operador em 19/12/2026 (meetings/2026-12-19-10.md). Como a equipe e os serviços se autenticam na função está em aberto (PEND-009).

## RN-064 — Limite de tentativas de login
> state: draft

Se houver 5 tentativas erradas de login para o mesmo CPF ou usuário, ou a partir da mesma origem, a função de login deve bloquear novas tentativas por 15 minutos. _(confirmada pelo operador em 19/12/2026; padrão unwanted)_

> Origem: decisão do operador em 19/12/2026 (meetings/2026-12-19-12.md).

<!-- 5. Qualidade e entrega -->

## RN-052 — Cobertura mínima de 80%
> state: draft

Se a cobertura de testes de um microsserviço ou do Mekano-Serverless ficar abaixo de 80%, o CI deve falhar; a evidência de cobertura fica versionada no README. No repositório de observabilidade, que só tem infraestrutura como código e configuração, o CI deve falhar se a validação do Terraform, a formatação, o lint ou o Sonar falharem, no lugar da cobertura. _(confirmada pelo operador em 19/12/2026; padrão unwanted)_

> Detalhada pela CR-008 em 19/12/2026.

> Detalhada pela CR-007 em 19/12/2026.

> Promovida do PEND-F4-04 em 19/12/2026.

## RN-053 — SonarCloud no CI
> state: draft

O CI de todo microsserviço, do Mekano-Serverless e do repositório de observabilidade deve rodar o SonarCloud com gate de qualidade. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Detalhada pela CR-007 em 19/12/2026.

> Promovida do PEND-F4-05 em 19/12/2026.

## RN-054 — BDD no fluxo de pagamento
> state: draft

O fluxo de orçamento e pagamento do Billing deve ter testes BDD executáveis. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Promovida do PEND-F4-03 em 19/12/2026.

## RN-055 — Proteção da main
> state: draft

A `main` de todo microsserviço deve exigir PR, CI verde (build, testes, cobertura e Sonar) e pelo menos 1 aprovação. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Promovida do PEND-F4-07 em 19/12/2026.

## RN-056 — Observabilidade
> state: draft

Todo microsserviço deve expor métricas, logs em JSON, identificador de correlação e rastreamento distribuído, e Prometheus e Grafana são a ferramenta de observabilidade (ADR-011). A pilha de observabilidade (Prometheus, Grafana, Loki, Alloy e Tempo) deve rodar no cluster e monitorar os cinco serviços, com painéis e alertas, e o repositório de observabilidade passa a fazer parte do produto. A senha do Grafana deve ficar em segredo fora do repositório, a senha exposta deve ser trocada, o acesso deve ser restrito, e métricas, logs e traces devem ser retidos por 7 dias. _(confirmada pelo operador em 19/12/2026; padrão ubiquitous)_

> Detalhada pela CR-008 em 19/12/2026.

> Detalhada pela CR-006 em 19/12/2026.

> Alterada pela CR-012 em 22/12/2026: pilha no cluster e rastreamento distribuído (ADR-026).

> Promovida do PEND-F4-08 em 19/12/2026.


---

## 6. Dados e Campos

A definir na tradução técnica (`specs/DATA_MODEL.md`), com base em `reverse/` (40 tabelas e 1 view no total).

---

## 7. Casos de Uso / Fluxos

1. Recepcionista abre a OS com cliente e veículo (RN-005).
2. Mecânico faz o diagnóstico; o Billing gera o orçamento (RN-016).
3. Cliente aprova (com ou sem saldo, RN-011) ou reprova (RN-019); o prazo de 72h vale (RN-017).
4. A Execução executa e finaliza a OS (RN-007); o Supplies baixa o estoque (RN-036).
5. Ao finalizar, o Billing cobra (RN-014); o cliente paga pelo Mercado Pago e o pagamento aprovado libera a entrega (RN-022 a RN-027).
6. Recepcionista entrega o veículo.
7. Cancelamento a qualquer momento antes de Finalizada (RN-001, RN-004, RN-009).

---

## 8. Saídas e Integrações

- Mercado Pago (pagamentos e webhook).
- Notificação ao cliente por WhatsApp, pela Evolution API, enviada pelo Billing (RN-028).
- Eventos entre OS, Billing, Execution e Supplies (RN-029, RN-036, RN-009).

---

## 9. Persistência e Auditoria

| Entidade | Tabela | Propósito | Rastreabilidade |
|---|---|---|---|
| Histórico de status da OS | A definir | Auditoria de mudanças de status | RN-006 |
| Fila e histórico de execução | DynamoDB | Fila ordenada e histórico | RN-013, RN-051 |
| Correção de CPF | A definir | Auditoria da correção | RN-034 |

---

## 10. Decisões e Fora de Escopo

| Item | Decisão | Razão |
|---|---|---|
| Login do cliente por CPF com JWT | Dentro do escopo (ADR-017, substitui a ADR-001) | Função do Mekano-Serverless; ver RN-062 e RN-063 |
| Infraestrutura do monólito | Desligada de propósito (ADR-002) | Legado substituído |
| Seed e admin padrão | Aceitos em todos os ambientes (ADR-003) | Projeto acadêmico |
| Código HTTP de conflito de estado | 409 em todos os serviços (ADR-004) | Padrão único |
| Migração de dados | Não haverá (ADR-005) | Serviços começam com dados novos |
| Front-end | Não existe (ADR-006) | API apenas |
| LGPD | Sem tratamento (ADR-007) | Dados fictícios |
| Cache da OS | Atraso de até 2 minutos aceito (ADR-008) | Aceitável |
| NoSQL | Execution em DynamoDB (ADR-009) | Domínio por chave |
| Saga | Coreografada (ADR-010) | Já adotada pela OS e Execution |
| Observabilidade | Prometheus e Grafana (ADR-011) | Equivalente |
| Busca de cliente pela função de login | A função consulta a API interna do Registry (ADR-025, CR-011) | Nenhum serviço acessa o banco de outro |
| Nota fiscal de serviço | Fora do escopo (ADR-013) | Só aparece no mapa de processos |
| Estoque mínimo | Abaixo do mínimo, não "atinge ou abaixo" (ADR-014) | Mantém a RN-038 |

> Pontos técnicos decididos para desenvolvimento direto (sem RN): consistência transacional ao consumir mensagens, limites de texto na OS, travar linhas do outbox, prazos em UTC, documentação do repositório, endurecimento de infraestrutura e backup, credenciais padrão do banco.

---

## 11. Questões em Aberto

## PEND-001 — Pausa da execução
> state: resolved

**Promovida a RN-057 em 19/12/2026.** A pausa é interna à Execução e o tempo médio a inclui. (origem: BC Execution, pend. 011)

## PEND-002 — Busca de cliente por CPF
> state: resolved

**Fechada como decisão (ADR-012) em 19/12/2026.** A função de login lê o banco do Registry. (origem: BC Registry, pend. 013) **Alterada pela CR-011 (ADR-025): a função passa a usar a API do Registry.**

## PEND-003 — Reversão da finalização versus Saga
> state: resolved

**Destino: CR-001 em 19/12/2026.** A finalização é compensada por evento, conforme a Saga (RN-049); a RN-014 foi reescrita.

## PEND-004 — Validação de CPF e CNPJ
> state: resolved

**Promovida a RN-058 em 19/12/2026.**

## PEND-005 — Prazo e cobrança dos adendos
> state: resolved

**Promovida a RN-059 em 19/12/2026.**

## PEND-006 — Matriz de perfis e aprovador de compras
> state: resolved

**Promovida a RN-060 em 19/12/2026.** A matriz de permissões por endpoint será desenhada na tradução técnica, a partir das RNs.

## PEND-007 — Nota fiscal de serviço
> state: resolved

**Fechada como decisão (ADR-013) em 19/12/2026.** A emissão de nota fiscal de serviço fica fora do escopo.

## PEND-008 — Critério do estoque mínimo
> state: resolved

**Fechada como decisão (ADR-014) em 19/12/2026.** Vale "abaixo do mínimo" (RN-038).

## PEND-009 — Autenticação da equipe e dos serviços na função de login
> state: resolved

**Resolvida em 19/12/2026 (CR-007, RN-063):** equipe com usuário e senha no Registry, serviços com identificador e segredo. A função de login hoje só valida o CPF do cliente. Como a equipe (mecânico, recepção, almoxarife e administrador) e os serviços provam quem são para receber o token (RN-063): usuário e senha, chave, segredo? (origem: reverse do Mekano-Serverless, meetings/2026-12-19-10.md)

## PEND-010 — Papel do mekano-shared-infra e dos repositórios de infraestrutura
> state: resolved

**Resolvida em 19/12/2026 (CR-007, RN-050, ADR-019):** cada serviço provisiona tudo no seu repositório; o shared-infra e os repositórios arquivados são só referência. O operador definiu que cada repositório de serviço tem a sua infraestrutura e o seu banco (RN-050, RN-051). Falta decidir o papel do mekano-shared-infra (rede, cluster e filas compartilhados, hoje com uma stack por serviço dentro dele), dos repositórios arquivados Mekano-Infrastructure-K8s e Mekano-Infrastructure-Database, e qual branch do shared-infra vale (develop ou main). (origem: reverse da infraestrutura, meetings/2026-12-19-10.md)

## PEND-011 — Rota pública do login
> state: resolved

**Resolvida em 19/12/2026 (CR-007, RN-062):** a rota é POST /auth/token. A rota do login diverge entre o README e o gateway do repositório K8s (`POST /auth/token`) e o gateway do mekano-shared-infra (`POST /api/auth/token`). Qual vale para o produto? (RN-062; origem: reverse do Mekano-Serverless)

## PEND-012 — Prioridade manual e estados do Execution na fila
> state: resolved

**Resolvida em 19/12/2026 (CR-007, RN-013):** 9 é a prioridade mais alta; FINALIZACAO_SOLICITADA e FALHA_FINALIZACAO ficam fora da fila. Qual a direção da prioridade manual de 0 a 9 (9 é a mais alta?) e onde ficam os estados FINALIZACAO_SOLICITADA e FALHA_FINALIZACAO na ordem da fila (RN-013)?

## PEND-013 — Evolution API e telefone do seed
> state: resolved

**Resolvida em 19/12/2026 (CR-007, RN-028):** a Evolution API é implantada pelo repositório do Billing; o telefone do seed é um número fictício a definir nos dados de teste. Onde roda a Evolution API (endpoint e instância) e qual telefone vai no seed do Registry (RN-028, RN-061)?

## PEND-014 — Endpoint interno de movimentos de estoque e perfis lidos pelo login
> state: resolved

**Resolvida em 19/12/2026 (CR-007, ADR-020):** o endpoint interno de movimentos é mantido para uso operacional; o login lê e usa os perfis do cadastro. O endpoint POST /internal/estoque/movimentos ficou sem chamador entre serviços: mantém para uso operacional ou remove? E o que fazer com a coluna de perfis (roles) que o código do login lê (ADR-018)?
