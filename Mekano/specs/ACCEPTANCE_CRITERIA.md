---
project: Mekano
module: acceptance
audience: [technical]
status: draft
---

# Acceptance Criteria — Mekano

> **Derived from:** REQUIREMENTS.md (RN-001 a RN-064, CR-001, CR-002, CR-003, CR-004, CR-005, CR-006, CR-007, CR-008), DECISIONS.md (ADR-016, ADR-017, ADR-018, ADR-019, ADR-020, ADR-021; a ADR-015 foi substituída pela ADR-016, a ADR-001 pela ADR-017, a ADR-018 é ajustada pela ADR-020 e a ADR-019 pela ADR-021)
> **Last updated:** 20/12/2026 (CR-008)

Cenários em Gherkin (Dado, Quando, Então), um bloco por RN, derivados do padrão EARS de cada regra. Os códigos HTTP seguem `API_CONTRACTS.md` (ADR-004: conflito de estado é 409). Cenários marcados **(em aberto)** dependem de ponto ainda sem resposta do operador (`ARCHITECTURE.md` §9.2) e não fixam esse ponto. As RNs detalhadas pela CR-002 (RN-011, 013, 014, 020, 022, 024, 028, 034, 044, 046, 059), pela CR-003 (RN-028, 030, 034, 041, 043, 044, 046, 058, 059) pela CR-004 (RN-028, 043, 046, 059, 061) e pela CR-005 (RN-003, 013, 018, 020, 028, 038, 043, 059; decisão técnica da RN-031) pela CR-007 (RN-013, 028, 050, 052, 053, 062, 063; sem mudança de RN em RN-010, 011 e 037) e pela CR-008 (RN-028, 050, 052, 056, 062, 063 e a nova RN-064) foram atualizadas; a RN-061 é nova (CR-003) e foi detalhada pela CR-004. Termos conforme `glossaries/`.

---

## RN-001 — Cancelamento antes de Finalizada

### Cenário: recepcionista cancela OS em execução
- Dado uma OS no status Em execução
- Quando o recepcionista cancela a OS informando o motivo
- Então a OS fica Cancelada e o evento `OSCancelada` é publicado

### Cenário: mecânico cancela OS em diagnóstico
- Dado uma OS no status Em diagnóstico
- Quando o mecânico cancela a OS
- Então a OS fica Cancelada

### Cenário: cliente tenta cancelar
- Dado uma OS Recebida
- Quando o cliente tenta cancelar a OS
- Então a resposta é 403 e a OS não muda

## RN-002 — OS Finalizada não é cancelada

### Cenário: cancelamento de OS Finalizada
- Dado uma OS no status Finalizada
- Quando o recepcionista tenta cancelá-la
- Então a resposta é 409, a OS segue Finalizada e pode ir a Entregue

## RN-003 — Cancelada pode virar Entregue

### Cenário: veículo devolvido após cancelamento
- Dado uma OS Cancelada
- Quando o recepcionista registra a entrega do veículo
- Então a OS passa de Cancelada para Entregue e o evento `OSEntregue` é publicado

### Cenário: Cancelada com entrega não liberada
- Dado uma OS Cancelada com `statusEntrega` Não liberada, porque o cliente recusou o orçamento e nunca houve pagamento
- Quando o recepcionista registra a entrega do veículo
- Então a OS passa de Cancelada para Entregue, sem 409, e o evento `OSEntregue` é publicado (CR-005)

### Cenário: a regra de liberação continua valendo fora da Cancelada
- Dado uma OS Finalizada com `statusEntrega` Não liberada
- Quando o recepcionista tenta entregar o veículo
- Então a resposta é 409 (ERR-053)

## RN-004 — Compensação ao cancelar em execução

### Cenário: peças e cobrança compensadas
- Dado uma OS Em execução com peças reservadas ou consumidas e cobrança paga
- Quando a OS é cancelada
- Então o Supplies devolve as peças ao estoque e o Billing estorna a cobrança paga

### Cenário: pagamento confirmado manualmente (CR-010)
- Dado uma OS Em execução cujo pagamento foi confirmado manualmente
- Quando a OS é cancelada
- Então o Billing emite o evento de estorno e gera alerta para a recepção realizar o estorno manual

## RN-005 — Veículo pertence ao cliente da OS

### Cenário: veículo de outro cliente
- Dado um veículo que pertence a outro cliente
- Quando a recepção abre a OS com esse veículo
- Então a abertura é recusada com 422 e nenhuma OS é criada

### Cenário: veículo do cliente
- Dado um veículo do próprio cliente, ativo
- Quando a recepção abre a OS
- Então a OS é criada como Recebida com entrega Não liberada

## RN-006 — Autor de cada mudança de status

### Cenário: histórico gravado
- Dado uma OS Recebida
- Quando o mecânico inicia o diagnóstico
- Então o histórico registra status anterior e novo, usuário, perfil `MECANICO` e horário UTC

### Cenário: mudança por evento
- Dado uma OS Aguardando aprovação
- Quando o evento `OrcamentoAprovado` é consumido
- Então o histórico registra o perfil `SISTEMA`

## RN-007 — Execução finaliza a OS

### Cenário: finalização pelo evento
- Dado uma OS Em execução e uma execução concluída
- Quando o Execution publica `ExecucaoFinalizada`
- Então a OS vai a Finalizada e publica `OSFinalizada`

### Cenário: finalização direta não existe
- Dado uma OS Em execução
- Quando o mecânico tenta finalizá-la diretamente na OS
- Então o endpoint não existe (404 ou 405) e a OS não muda

## RN-008 — Reenvio seguro do evento de finalização

### Cenário: reenvio após falha
- Dado um `ExecucaoFinalizada` que não foi aplicado pela OS
- Quando o mesmo `eventId` é reenviado por `reprocessar-finalizacao`
- Então a OS o processa e finaliza, sem tratá-lo como duplicado

### Cenário: reenvio de evento já aplicado
- Dado um `ExecucaoFinalizada` já aplicado
- Quando ele chega de novo
- Então a OS o ignora sem repetir efeitos

## RN-009 — Cancelamento encerra a execução

### Cenário: execução encerrada
- Dado uma execução em andamento de uma OS
- Quando o Execution recebe `OSCancelada`
- Então a execução vai a Cancelada e sai da fila

## RN-010 — Falha parcial em peças desfaz itens

### Cenário: segunda peça falha
- Dado um pedido com 3 peças, em que a segunda falha na reserva
- Quando a OS processa a reserva
- Então a reserva da primeira peça é desfeita e a operação inteira falha

## RN-011 — Aprovação sem saldo abre solicitação de compra

### Cenário: aprovação sem estoque
- Dado um orçamento com peça sem saldo suficiente
- Quando o cliente aprova o orçamento
- Então a aprovação é mantida, a OS vai a Aguardando execução e publica o pedido de reserva de peças
- E o Supplies registra a reserva como pendente (disponível negativo) e abre requisição de compra pela quantidade faltante

### Cenário: a OS não chama o Supplies
- Dado uma aprovação de orçamento com peças
- Quando a OS processa a aprovação
- Então a reserva é pedida por evento e a OS não faz chamada REST ao Supplies

## RN-012 — OS consome orçamento gerado e expõe detalhamento

### Cenário: orçamento ligado à OS
- Dado uma OS Em diagnóstico finalizado
- Quando a OS consome `OrcamentoGerado`
- Então `GET /os/{id}/detalhamento` mostra o orçamento ligado à OS

## RN-013 — Ordem da fila de execução

### Cenário: ordenação
- Dado OS nos status Recebida, Em diagnóstico, Aguardando aprovação e Em execução
- Quando se consulta a fila
- Então a ordem é Em execução, Aguardando execução, Aguardando aprovação, Em diagnóstico e Recebida

### Cenário: prioridade manual dentro do status
- Dado duas OS no mesmo status com prioridades manuais diferentes (0 a 9)
- Quando se consulta a fila de execução
- Então a prioridade manual define a ordem entre elas, antes da data, e **9 é a mais alta** (CR-007)

### Cenário: prioridade 9 vem antes da 0
- Dado duas OS no mesmo status, uma com prioridade manual 9 e outra com 0, a de prioridade 0 mais antiga
- Quando se consulta a fila
- Então a OS de prioridade 9 aparece primeiro, mesmo sendo a mais nova (CR-007)

### Cenário: finalização solicitada e falha de finalização ficam fora da fila
- Dado uma execução em `FINALIZACAO_SOLICITADA` e outra em `FALHA_FINALIZACAO`
- Quando se consulta a fila de execução
- Então nenhuma das duas aparece, como as Finalizadas e as Entregues (CR-007)

### Cenário: mesma prioridade
- Dado duas OS no mesmo status e com a mesma prioridade manual
- Quando se consulta a fila
- Então a mais antiga vem primeiro

### Cenário: encerradas ficam de fora
- Dado OS Finalizadas e Entregues
- Quando se consulta a fila
- Então elas não aparecem

### Cenário: OS recriada na fila entra com a data da recriação
- Dado uma OS que voltou a Aguardando aprovação por recusa de reserva, com prioridade manual 7, e foi reaprovada
- Quando o Execution a recria na fila
- Então a data de entrada na fila é o instante da recriação, a prioridade manual 7 é mantida e a OS fica depois, na mesma prioridade, das OS que já estavam na fila do mesmo status (CR-005)

## RN-014 — Falha na cobrança reverte a finalização

### Cenário: compensação por evento
- Dado uma OS Finalizada cuja cobrança automática falhou
- Quando o Billing publica `CobrancaFalhou`
- Então a OS volta ao status anterior (Em execução) e publica `OsTransitioned`, sem chamada direta entre serviços

### Cenário: baixa de peças desfeita e execução reaberta
- Dado uma OS que voltou de Finalizada por falha de cobrança, cujas peças tinham baixa definitiva
- Quando o Supplies e o Execution consomem `OsTransitioned`
- Então a baixa das peças é desfeita e a execução reabre em Em reparo

### Cenário: OS já entregue
- Dado uma OS Entregue
- Quando chega `CobrancaFalhou`
- Então a OS não é revertida

## RN-015 — Aprovação simulada só em desenvolvimento

### Cenário: desenvolvimento local
- Dado o ambiente de desenvolvimento ou teste local
- Quando se chama `simular-aprovacao`
- Então a execução avança

### Cenário: demonstração
- Dado o ambiente de demonstração ou produção
- Quando se chama `simular-aprovacao` ou `simular-pagamento`
- Então a resposta é 403 e nada avança

## RN-016 — Orçamento gerado a partir do diagnóstico

### Cenário: diagnóstico finalizado
- Dado um diagnóstico finalizado com 1 serviço e 2 peças
- Quando o Billing consome `DiagnosticoFinalizado`
- Então é criado um orçamento Pendente com os 3 itens e seus valores unitários, e o evento `OrcamentoGerado` é publicado

### Cenário: orçamento criado por requisição manual (CR-010)
- Dado uma OS existente
- Quando o orçamento é criado por requisição manual para essa OS
- Então o Billing obtém o cliente da OS, e o aviso ao cliente (RN-028) pode ser enviado

## RN-017 — Expiração do orçamento em 72 horas

### Cenário: sem aprovação em 72 h
- Dado um orçamento Pendente há mais de 72 horas
- Quando o job de expiração roda
- Então o orçamento fica Expirado, `OrcamentoExpirado` é publicado, a OS é cancelada e o cliente é avisado

### Cenário: aprovação após o prazo
- Dado um orçamento já Expirado
- Quando o cliente tenta aprová-lo
- Então a resposta é 409

## RN-018 — Um orçamento vigente por OS

### Cenário: segundo orçamento com o primeiro vigente
- Dado uma OS com orçamento Pendente ou Aprovado
- Quando se tenta criar outro orçamento inicial para a mesma OS
- Então a criação é recusada com 409

### Cenário: OS inexistente
- Dado uma OS que não existe
- Quando se tenta criar orçamento
- Então a resposta é 404

### Cenário: novo após reprovação
- Dado o orçamento anterior Reprovado
- Quando um novo orçamento é gerado
- Então ele é aceito

### Cenário: orçamento cancelado e substituído não gera evento para a OS
- Dado um orçamento aprovado cancelado e substituído por recusa de reserva (RN-043)
- Quando o Billing o cancela e gera o novo orçamento
- Então nenhum evento de cancelamento do orçamento é publicado para a OS, a OS não é cancelada e o único evento é o `OrcamentoGerado` do novo orçamento (CR-005)

## RN-019 — Motivo opcional na reprovação

### Cenário: reprovação sem motivo
- Dado um orçamento Pendente
- Quando o cliente reprova sem informar motivo
- Então a reprovação é aceita e `OrcamentoReprovado` segue sem motivo

### Cenário: reprovação com motivo
- Dado um orçamento Pendente
- Quando o cliente reprova informando o motivo
- Então o evento `OrcamentoReprovado` leva o motivo à OS

## RN-020 — Adendos de orçamento

### Cenário: adendo aprovado
- Dado uma OS Em execução com orçamento aprovado e um novo problema encontrado
- Quando o mecânico pede o adendo, o Billing o emite e o cliente o aprova
- Então a OS é atualizada com o novo escopo

### Cenário: quem emite o adendo
- Dado uma OS Em execução com orçamento aprovado
- Quando o mecânico pede um adendo
- Então o adendo é emitido pelo Billing, e um perfil sem permissão (por exemplo, o cliente) recebe 403

### Cenário: adendo recusado
- Dado um adendo Pendente
- Quando o cliente o recusa
- Então o item adicional é descartado, a OS segue com o escopo original e **não** é cancelada

### Cenário: itens guardam o orçamento ou adendo de origem
- Dado uma OS Em execução com itens do orçamento inicial e um adendo aprovado
- Quando a OS atualiza o escopo com o adendo
- Então cada item da OS guarda o orçamento ou adendo de onde veio (CR-005)

### Cenário: a OS retira os itens de um adendo recusado pela origem
- Dado uma OS Em execução com itens do orçamento inicial e itens de um adendo
- Quando o adendo é recusado ou expira
- Então a OS retira apenas os itens cuja origem é esse adendo e mantém os do orçamento inicial (CR-005)

## RN-021 — Valor unitário maior que zero

### Cenário: valor zero
- Dado um item de orçamento, peça ou serviço com valor unitário 0
- Quando o cadastro ou a criação é enviado
- Então a resposta é 400 e nada é gravado

## RN-022 — Pagamento aprovado libera a OS

### Cenário: pagamento aprovado
- Dado um pedido de pagamento Aguardando pagamento
- Quando o Mercado Pago informa pagamento aprovado
- Então o Billing registra o pagamento, publica `PagamentoConfirmado` e a OS libera a entrega

### Cenário: pagamento ao finalizar a OS
- Dado uma OS que acabou de ser Finalizada
- Quando o Billing gera a cobrança automática e o cliente paga pelo Mercado Pago
- Então o pagamento aprovado libera a entrega, o status da OS não muda, e o recepcionista consegue entregar o veículo

### Cenário: entrega antes do pagamento
- Dado uma OS Finalizada com cobrança ainda não paga
- Quando o recepcionista tenta entregar o veículo
- Então a resposta é 409 e a entrega segue bloqueada

### Cenário: pagamento manual pela recepção
- Dado uma OS Finalizada com cobrança em aberto
- Quando o recepcionista confirma o pagamento manual
- Então o pagamento é registrado e a entrega é liberada

### Cenário: em análise
- Dado um pedido Aguardando pagamento
- Quando o Mercado Pago informa "em análise"
- Então a OS não é liberada

## RN-023 — Pagamento duplicado é estornado

### Cenário: segundo pagamento (manual ou QR)
- Dado um orçamento que já recebeu um pagamento válido
- Quando chega outro pagamento para o mesmo orçamento
- Então o excedente é estornado e conta um único pagamento válido

## RN-024 — Pagamento recusado ou expirado

### Cenário: recusa
- Dado um pedido de pagamento
- Quando o pagamento é recusado ou expira
- Então a entrega segue bloqueada (entrega Não liberada), aguardando pagamento, sem status novo na OS
- E nova cobrança é permitida e o Billing avisa a recepção por WhatsApp, no número configurado no Billing

## RN-025 — Novo pedido de pagamento

### Cenário: pedido expirado
- Dado um pedido Expirado de um orçamento aprovado
- Quando se gera novo pedido
- Então é criado um novo pedido para o mesmo orçamento

## RN-026 — Estorno bloqueia a entrega

### Cenário: estorno antes da entrega
- Dado uma OS com entrega liberada e veículo não entregue
- Quando o pagamento é estornado
- Então o Billing publica `PagamentoEstornado` e a entrega volta a ficar bloqueada, e `entregar` responde 409

## RN-027 — Webhook exige assinatura válida

### Cenário: assinatura inválida ou ausente
- Dado um aviso do Mercado Pago sem assinatura válida
- Quando ele chega ao webhook
- Então o Billing o recusa com 401 e não altera pedidos

## RN-028 — Avisos ao cliente

### Cenário: eventos que avisam
- Dado um orçamento gerado, aprovado ou expirado, ou um pagamento confirmado
- Quando o evento ocorre
- Então o Billing envia WhatsApp ao cliente, pela Evolution API (implantada pelo Billing, com schema próprio no banco do Billing, CR-008)

### Cenário: aviso à recepção
- Dado um pagamento recusado ou expirado
- Quando o Billing registra o fato
- Então a recepção é avisada por WhatsApp pelo Billing, no número configurado (RN-061)

### Cenário: falha no envio não desfaz o fato de negócio
- Dado um orçamento gerado, aprovado ou expirado, ou um pagamento confirmado, e a Evolution API indisponível
- Quando o Billing tenta enviar o aviso por WhatsApp e falha
- Então o orçamento ou o pagamento continua como foi gravado, nada é desfeito e o Billing registra o aviso com status de falha e o número de tentativas

### Cenário: reenvio após falha
- Dado um aviso registrado com falha e ainda abaixo do limite de 3 reenvios
- Quando o Billing tenta reenviar e a Evolution API responde
- Então o aviso fica enviado e nenhum alerta é gerado

### Cenário: intervalos do reenvio
- Dado um aviso por WhatsApp cujo envio falhou
- Quando o Billing reenvia e falha de novo
- Então os reenvios acontecem até 3 vezes, após 1, 5 e 15 minutos da falha anterior (CR-005)

### Cenário: falha persistente gera alerta
- Dado um aviso cujos 3 reenvios (após 1, 5 e 15 minutos) falharam
- Quando o 3º reenvio falha
- Então o aviso fica com falha definitiva, o Billing gera alerta e métrica (RN-048) e o fato de negócio segue intacto

### Cenário: registro sem telefone
- Dado um aviso ao cliente registrado pelo Billing
- Quando se consulta o registro do aviso
- Então ele liga o aviso ao cliente por identificador e não contém o telefone

### Cenário: Evolution API implantada pelo Billing
- Dado o repositório do Billing
- Quando se verifica a implantação da Evolution API
- Então os manifestos (copiados de `k8s/evolution*.yaml` do repositório K8s arquivado) criam a instância `mekano`, a chave da API vem de segredo e o volume persistente guarda a sessão do WhatsApp (CR-007, PEND-013)

### Cenário: chave da Evolution API fora do repositório
- Dado o repositório do Billing e o ambiente implantado
- Quando se procura a chave da Evolution API
- Então ela existe só em segredo (Secrets Manager ou Secret K8s) e nunca versionada (CR-007)

### Cenário: Evolution API com schema próprio no banco do Billing
- Dado a Evolution API implantada pelo repositório do Billing
- Quando se verifica onde ela guarda os dados
- Então ela usa um schema próprio no banco do Billing, isolado do schema de negócio, sem banco à parte e sem o RDS do monólito; a URL de conexão e a senha ficam em segredo, nunca no repositório (CR-008)

## RN-029 — Eventos entre Billing e OS

### Cenário: formato entendido pela OS
- Dado um orçamento aprovado, reprovado ou expirado, ou um pagamento confirmado
- Quando o Billing publica o evento
- Então a OS o consome sem descartá-lo e o Billing reage a `DiagnosticoFinalizado`, `OSFinalizada` e `OSCancelada`

## RN-030 — Cliente pessoa física

### Cenário: pessoa física com CPF
- Dado um cadastro com CPF válido, telefone e sem outro cliente ativo com esse CPF
- Quando o cadastro é enviado
- Então o cliente é criado, identificado pelo CPF

### Cenário: sem cliente pessoa jurídica
- Dado um cadastro que traz CNPJ ou tipo de pessoa em vez de CPF
- Quando enviado
- Então o cadastro não é aceito, porque o produto só trata pessoa física (ADR-016)

## RN-031 — Exclusão bloqueada com OS não encerrada

### Cenário: cliente com OS ativa
- Dado um cliente com OS Em execução
- Quando se tenta excluir o cliente
- Então o Registry consulta a OS e recusa com 409

### Cenário: peça só em OS encerradas
- Dado uma peça cujas OS estão Entregues ou Canceladas
- Quando se exclui a peça
- Então a exclusão lógica é feita

### Cenário: peça em item de OS não encerrada
- Dado uma peça usada em um item de uma OS Em execução
- Quando se tenta excluir a peça
- Então o Registry consulta a OS por essa peça e recusa com 409; a consulta é feita pela referência do item da OS (índice por `REFERENCIA_UUID`, decisão técnica, CR-005)

## RN-032 — Inativação em cascata

### Cenário: cliente inativado
- Dado um cliente com 2 veículos ativos
- Quando o cliente é inativado
- Então os 2 veículos ficam inativos

### Cenário: reativar veículo com cliente inativo
- Dado um veículo inativo de cliente inativo
- Quando se reativa o veículo
- Então a resposta é 409

## RN-033 — Consulta de registro inativo

### Cenário: consulta por uuid
- Dado uma peça inativa
- Quando se consulta pelo identificador
- Então a resposta é 200 com `isActive: false`

## RN-034 — Correção de CPF por administrador

### Cenário: administrador corrige
- Dado um cliente com CPF errado
- Quando o administrador envia um CPF válido e livre
- Então o CPF muda e a correção registra quem, quando e o valor anterior

### Cenário: CPF já pertence a outro cliente
- Dado um CPF de outro cliente ativo
- Quando o administrador tenta usá-lo na correção
- Então a resposta é 409 e nada muda

### Cenário: usuário comum
- Dado um recepcionista
- Quando tenta alterar o CPF
- Então a resposta é 403 e o CPF não muda

## RN-035 — Endereço com número e bairro opcionais

### Cenário: sem número e bairro
- Dado um cadastro sem número e sem bairro
- Quando enviado
- Então o cliente é criado

## RN-036 — Baixa e liberação por eventos da OS

### Cenário: OS finalizada
- Dado peças reservadas para uma OS
- Quando o Supplies consome `OSFinalizada`
- Então dá a baixa definitiva das peças

### Cenário: OS cancelada
- Dado peças reservadas para uma OS
- Quando o Supplies consome `OSCancelada`
- Então libera as reservas, sem a OS chamar a liberação

## RN-037 — Baixa manual só pelo almoxarife

### Cenário: almoxarife
- Dado uma peça com saldo
- Quando o almoxarife dá baixa manual
- Então o saldo diminui

### Cenário: outro perfil
- Dado um administrador ou recepcionista
- Quando tenta a baixa manual
- Então a resposta é 403

### Cenário: endpoint de movimentos mantido para uso operacional do almoxarife
- Dado o endpoint `POST /internal/estoque/movimentos`, que nenhum serviço chama (a OS pede reserva, baixa e liberação por evento)
- Quando o almoxarife o usa para um movimento operacional
- Então o Supplies aplica o movimento; o administrador, a recepção e o mecânico recebem 403 (RN-037 prevalece; CR-007, PEND-014a)

## RN-038 — Solicitação de compra abaixo do mínimo

### Cenário: abaixo do mínimo
- Dado uma peça ativa com mínimo 5 e disponível 5
- Quando uma movimentação deixa o disponível em 4
- Então abre-se uma solicitação de compra

### Cenário: já há solicitação pendente para a peça
- Dado uma peça ativa com mínimo 5 e uma solicitação de compra por estoque mínimo Aberta ou Enviada
- Quando uma movimentação deixa o disponível abaixo do mínimo
- Então nenhuma outra solicitação é aberta e a movimentação segue sem erro (CR-005)

### Cenário: solicitação anterior deixou de ser pendente
- Dado uma peça abaixo do mínimo cuja solicitação anterior foi aprovada, recebida ou cancelada
- Quando uma movimentação reavalia o estoque e o disponível segue abaixo do mínimo
- Então uma nova solicitação pode ser aberta

### Cenário: igual ao mínimo
- Dado uma peça ativa com mínimo 5
- Quando o disponível fica em 5
- Então nenhuma solicitação é aberta (ADR-014)

### Cenário: mínimo zero
- Dado uma peça com mínimo 0
- Quando o disponível cai
- Então nenhuma solicitação é aberta

## RN-039 — Perfil almoxarife

### Cenário: gestão de estoque
- Dado um almoxarife autenticado
- Quando gerencia peças, estoque, baixas e solicitações de compra
- Então as operações são aceitas

## RN-040 — Uma nota fiscal ativa por requisição

### Cenário: segunda nota
- Dado uma requisição com NF ativa
- Quando se registra outra NF
- Então a resposta é 409 e o estoque não é creditado de novo

### Cenário: após cancelar
- Dado a NF anterior cancelada
- Quando se registra nova NF
- Então ela é aceita

## RN-041 — Conferência da nota fiscal

### Cenário: total divergente
- Dado uma NF cujo total difere da soma de quantidade x valor unitário dos itens
- Quando é registrada
- Então a resposta é 400

### Cenário: NF com fornecedor
- Dado uma NF conferida
- Quando registrada
- Então guarda o nome do fornecedor, sem CNPJ (ADR-016)

## RN-042 — Cancelar nota fiscal sem saldo negativo

### Cenário: estoque já consumido
- Dado uma NF cujo cancelamento deixaria o disponível abaixo de zero
- Quando se cancela
- Então a resposta é 409 e nada muda

## RN-043 — Peça validada no Registry

### Cenário: peça inativa
- Dado uma peça inativa ou inexistente no Registry
- Quando se tenta movimentar ou consultar o estoque
- Então o Supplies recusa

### Cenário: recusa da reserva devolve a OS a Aguardando aprovação
- Dado uma OS Aguardando execução cujo pedido de reserva inclui uma peça inexistente ou inativa no Registry
- Quando o Supplies recusa a reserva e publica `ReservaPecasRecusada` (nome proposto)
- Então a OS volta a Aguardando aprovação, o histórico registra o perfil `SISTEMA` e os itens já reservados do pedido são desfeitos

### Cenário: recusa de reserva refaz o orçamento
- Dado uma OS que voltou a Aguardando aprovação porque o Supplies recusou a reserva, com orçamento inicial aprovado
- Quando o Billing consome o pedido para refazer o orçamento (`RefazerOrcamentoSolicitado`, nome proposto)
- Então o orçamento aprovado fica cancelado e substituído, um novo orçamento Pendente é gerado com os mesmos itens, o prazo de 72 horas recomeça e a OS passa a apontar para o novo orçamento
- E o cliente é avisado do novo orçamento por WhatsApp e a OS não é cancelada

### Cenário: o orçamento cancelado não pode ser aprovado
- Dado o orçamento aprovado que foi cancelado e substituído
- Quando alguém tenta aprová-lo ou reprová-lo
- Então a resposta é 409 e nada muda

### Cenário: Execution tira a OS da fila e a recria na reaprovação
- Dado uma OS na fila do Execution em Aguardando execução
- Quando o Execution consome a volta da OS a Aguardando aprovação
- Então a OS sai da fila e, quando o cliente aprova o novo orçamento e a OS volta a Aguardando execução, o Execution a recria na fila

### Cenário: reaprovação depois da recusa
- Dado uma OS Aguardando aprovação com o orçamento refeito
- Quando o cliente aprova o novo orçamento
- Então a OS vai a Aguardando execução e publica de novo o pedido de reserva de peças

### Cenário: a OS reaprovada entra na fila com a data da recriação
- Dado uma OS reaprovada depois da recusa de reserva
- Quando o Execution a recria na fila
- Então a data de entrada na fila é a da recriação e a prioridade manual anterior é mantida (CR-005)

### Cenário: recusa vinda de adendo com a OS em execução
- Dado uma OS Em execução cujo adendo aprovado teve a reserva das peças recusada pelo Supplies
- Quando a OS processa a recusa
- Então a OS continua Em execução, não volta a Aguardando aprovação, a execução e a fila não mudam
- E só o adendo volta a pendente de aprovação, sem novo orçamento inicial e sem cancelar a OS

### Cenário: o prazo do adendo recomeça ao voltar a pendente
- Dado um adendo aprovado cuja reserva foi recusada e que voltou a pendente 30 horas depois de emitido
- Quando o Billing o devolve a Pendente
- Então o prazo de aprovação é recalculado e passa a valer 72 horas a partir da volta, e não restam 42 horas (CR-005)

### Cenário: itens do adendo devolvido saem do escopo pela origem
- Dado uma OS Em execução cujo adendo teve a reserva recusada
- Quando o adendo volta a pendente
- Então a OS retira os itens cuja origem é o adendo e os devolve ao escopo só na reaprovação (CR-005)

## RN-044 — Requisição de compra pela OS e aprovação

### Cenário: falta de peça
- Dado uma OS com peça faltante
- Quando a falta é detectada
- Então gera-se requisição de compra pela quantidade faltante, em estado pendente

### Cenário: aberta ou enviada conta como pendente
- Dado uma requisição de compra Aberta e outra Enviada
- Quando o administrador consulta as requisições pendentes
- Então as duas contam como pendentes e podem ser aprovadas

### Cenário: sequência da requisição
- Dado uma requisição pendente
- Quando o administrador a aprova e depois a nota fiscal que confere é registrada
- Então a requisição passa de pendente a aprovada e, ao registrar a nota, a recebida

### Cenário: nota antes da aprovação
- Dado uma requisição ainda pendente
- Quando se tenta registrar a nota fiscal
- Então a resposta é 409

## RN-045 — Limite de 100 itens por requisição

### Cenário: 101 itens
- Dado uma requisição de compra com 101 itens
- Quando enviada
- Então a resposta é 400 com mensagem clara

### Cenário: 100 itens
- Dado uma requisição com 100 itens
- Quando enviada
- Então é aceita

## RN-046 — Autenticação, perfis e token de serviço

### Cenário: sem token
- Dado qualquer endpoint dos 5 serviços
- Quando é chamado sem token
- Então a resposta é 401

### Cenário: perfil errado
- Dado um recepcionista
- Quando chama um endpoint exclusivo do administrador
- Então a resposta é 403

### Cenário: status da OS exige login
- Dado `GET /os/{id}/status` chamado sem token
- Quando o serviço o recebe
- Então a resposta é 401; com o token do cliente dono da OS, a resposta é 200

### Cenário: cliente consulta OS de outro cliente
- Dado um cliente autenticado e uma OS que pertence a outro cliente
- Quando ele chama `GET /os/{id}/status`
- Então a resposta é 403

### Cenário: equipe consulta qualquer OS
- Dado um recepcionista, um mecânico ou um administrador autenticado
- Quando chama `GET /os/{id}/status` de qualquer OS
- Então a resposta é 200

### Cenário: almoxarife consulta o status de qualquer OS
- Dado um almoxarife autenticado e uma OS de qualquer cliente
- Quando ele chama `GET /os/{id}/status`
- Então a resposta é 200

### Cenário: administrador herda perfis
- Dado um administrador
- Quando cancela uma OS, entrega um veículo ou cria uma requisição de compra
- Então as operações são aceitas, como as de recepção, mecânico e almoxarife

### Cenário: administrador não dá baixa manual
- Dado um administrador
- Quando tenta dar baixa manual no estoque
- Então a resposta é 403, porque a baixa manual é só do almoxarife (RN-037)

### Cenário: não existe perfil financeiro
- Dado um token com o papel `financeiro`
- Quando chama qualquer endpoint
- Então a resposta é 403; o pagamento manual é operado pela recepção

### Cenário: tokens emitidos pela função de login
- Dado um token emitido pela função de login do Mekano-Serverless (cliente, equipe ou serviço)
- Quando um serviço o recebe
- Então o serviço só o valida e nenhum dos 5 serviços emite tokens (ADR-017)

### Cenário: perfil do cliente no token
- Dado um token de cliente com `groups = ["cliente"]` e `sub` igual ao UUID do cliente
- Quando um serviço o valida
- Então o perfil é o valor `cliente` em `groups`, o serviço não exige perfil `CLIENTE` nem claim `clienteUuid`, e o cliente só acessa os recursos cujo dono é o `sub`

### Cenário: login só por CPF
- Dado o cadastro de clientes, que só tem pessoa física
- Quando a função de login busca o cliente
- Então a busca é só por CPF e a função lê apenas UUID, CPF, nome e status (ADR-016, ADR-018)

### Cenário: chamada entre serviços
- Dado a OS consultando o Registry
- Quando usa token de serviço
- Então a chamada é aceita; sem token de serviço, é recusada

## RN-047 — Mensagem inválida vai à fila de erros

### Cenário: mensagem incompleta
- Dado uma mensagem sem `eventId` ou `osUuid`
- Quando um consumidor a recebe
- Então ela vai direto à DLQ, com registro, sem novas entregas

## RN-048 — Alerta de falha de processamento

### Cenário: falha definitiva
- Dado o processamento de uma OS que falhou de forma definitiva
- Quando o limite é atingido
- Então são gerados alerta e métrica visíveis

## RN-049 — Saga coreografada

### Cenário: compensação por etapa
- Dado uma transação distribuída que falha numa etapa
- Quando o evento de falha é publicado
- Então cada serviço envolvido compensa por evento, sem orquestrador, e o README de cada serviço justifica a escolha

## RN-050 — Infraestrutura e deploy por serviço

### Cenário: serviço completo
- Dado qualquer um dos 5 serviços
- Quando se verifica o repositório
- Então há Terraform, manifestos Kubernetes e pipeline de deploy automático próprios

### Cenário: infraestrutura do Execution no repositório do Execution
- Dado o Execution, que usa DynamoDB e filas
- Quando se verifica o repositório do Execution
- Então a tabela DynamoDB, a fila, as permissões e os manifestos estão nele, e não em outro repositório (a infraestrutura de cada serviço fica no repositório do próprio serviço)

### Cenário: rede e cluster criados pelo repositório da OS
- Dado o Terraform do repositório da OS (Mekano-OS-Service-API)
- Quando se verifica o que ele provisiona
- Então ele cria a rede e o cluster compartilhados, além da infraestrutura e do banco da própria OS (ADR-021, CR-008)

### Cenário: os outros serviços fazem deploy no cluster compartilhado
- Dado Billing, Execution, Registry e Supplies
- Quando se verifica o Terraform, os manifestos e o pipeline de cada repositório
- Então cada um implanta no cluster criado pela OS, com namespace, banco e pipeline próprios, e **nenhum cria rede nem cluster** (ADR-021, CR-008)

### Cenário: deploy depende da OS
- Dado um serviço que não é a OS
- Quando a rede e o cluster da OS ainda não existem
- Então o deploy do serviço não é possível, e a ordem de implantação começa pela OS (consequência da ADR-021)

### Cenário: repositórios de infraestrutura compartilhada são só referência
- Dado o `mekano-shared-infra`, o Mekano-Infrastructure-K8s e o Mekano-Infrastructure-Database
- Quando se verifica de onde vêm a infraestrutura e o deploy dos serviços
- Então nenhum serviço depende deles para ser provisionado ou implantado: servem só de referência e de histórico, e o que for útil foi copiado para o repositório do serviço (ADR-019, PEND-010)

## RN-051 — Banco próprio, SQL e NoSQL

### Cenário: isolamento
- Dado qualquer serviço
- Quando se inspeciona o acesso a dados
- Então só o próprio serviço acessa o seu banco, sem exceção (CR-011), e o Execution usa DynamoDB

## RN-052 — Cobertura mínima de 80%

### Cenário: cobertura baixa
- Dado um serviço com cobertura de 79%
- Quando o CI roda
- Então o CI falha

### Cenário: evidência
- Dado cobertura de 80% ou mais
- Quando o CI passa
- Então a evidência está versionada no README

### Cenário: Mekano-Serverless abaixo de 80%
- Dado o Mekano-Serverless com cobertura de 79%
- Quando o CI roda
- Então o CI falha, e a evidência de 80% ou mais fica versionada no README do repositório (CR-007)

### Cenário: repositório de observabilidade sem cobertura de 80%
- Dado o repositório de observabilidade, que só tem Terraform e configuração
- Quando o CI roda
- Então não há gate de cobertura de 80%; o CI executa `terraform validate`, a verificação de formatação, o lint e o Sonar (CR-008)

### Cenário: validação do Terraform falha
- Dado um PR no repositório de observabilidade com Terraform inválido
- Quando o CI roda
- Então o CI falha na validação do Terraform (CR-008)

### Cenário: formatação ou lint falham
- Dado um PR no repositório de observabilidade com arquivo fora do formato ou com erro de lint
- Quando o CI roda
- Então o CI falha (CR-008)

### Cenário: Sonar reprovado na observabilidade
- Dado um PR no repositório de observabilidade com o gate do Sonar reprovado
- Quando o CI roda
- Então o CI falha (CR-008, RN-053)

## RN-053 — SonarCloud no CI

### Cenário: gate de qualidade
- Dado um PR em qualquer serviço
- Quando o CI roda
- Então o SonarCloud executa e o gate reprovado falha o CI

### Cenário: SonarCloud no Mekano-Serverless e na observabilidade
- Dado um PR no Mekano-Serverless ou no repositório de observabilidade
- Quando o CI roda
- Então o SonarCloud executa com gate de qualidade e o gate reprovado falha o CI (CR-007)

## RN-054 — BDD no fluxo de pagamento

### Cenário: BDD executável
- Dado o fluxo de orçamento e pagamento do Billing
- Quando o CI roda
- Então os cenários BDD (aprovação, pagamento aprovado, recusado, duplicado, webhook sem assinatura) executam

## RN-055 — Proteção da main

### Cenário: merge sem requisitos
- Dado um PR sem aprovação ou com CI vermelho
- Quando se tenta mesclar na `main`
- Então o merge é bloqueado

## RN-056 — Observabilidade

### Cenário: métricas, logs e correlação
- Dado qualquer serviço em execução
- Quando uma requisição chega com `X-Correlation-Id`
- Então os logs JSON trazem o identificador e `/q/metrics` expõe métricas Prometheus

### Cenário: rastreamento de uma OS entre serviços
- Dado os serviços enviando traces ao Tempo
- Quando uma ordem de serviço dispara uma chamada REST ou uma mensagem para outro serviço
- Então o Grafana mostra um único trace com os trechos dos serviços envolvidos (CR-012)

### Cenário: a pilha monitora os 5 serviços
- Dado a pilha de observabilidade (Prometheus, Grafana, Loki e Alloy)
- Quando se verifica a raspagem de métricas e o recebimento de logs
- Então OS, Billing, Execution, Registry e Supplies têm alvo de métricas e logs com rótulo de serviço, e não só o monólito

### Cenário: painéis e alertas por serviço
- Dado cada um dos 5 serviços
- Quando se abre o Grafana
- Então há painéis do serviço e alertas, e a falha definitiva de processamento gera alerta visível (RN-048)

### Cenário: ausência de dados alerta
- Dado um alerta de serviço sem nenhum dado chegando
- Quando o Grafana avalia a regra
- Então a ausência de dados dispara o alerta, e não é tratada como saudável (`noDataState` diferente de `OK`)

### Cenário: acesso ao Grafana limitado
- Dado o Grafana publicado
- Quando se verifica o acesso e as credenciais
- Então o acesso é restrito (sem acesso público) e não há senha de administrador padrão versionada no repositório (CR-008)

### Cenário: senha do Grafana em segredo
- Dado o repositório de observabilidade e o ambiente implantado
- Quando se procura a senha do Grafana
- Então ela existe só em segredo (Secrets Manager ou Secret K8s), fora do repositório, e nunca em log (CR-008)

### Cenário: senha exposta foi trocada
- Dado a senha de administrador do Grafana que esteve versionada no repositório
- Quando se verifica o ambiente implantado
- Então essa senha já não é aceita: foi trocada por uma nova, guardada em segredo (CR-008)

### Cenário: retenção de 7 dias
- Dado o Prometheus e o Loki implantados
- Quando se verifica a configuração de retenção
- Então métricas e logs são retidos por 7 dias, e os mais antigos são descartados (CR-008)

### Cenário: correlação entre serviços
- Dado uma requisição com `X-Correlation-Id` que atravessa mais de um serviço
- Quando se consultam os logs na pilha
- Então os logs dos serviços envolvidos podem ser encontrados pelo mesmo identificador

## RN-057 — Pausa da execução é interna

### Cenário: pausa
- Dado uma execução Em reparo
- Quando o mecânico pausa e depois retoma
- Então nenhum evento é enviado à OS e o tempo pausado conta no tempo médio de execução

## RN-058 — CPF válido e único

### Cenário: dígitos inválidos
- Dado um cadastro com CPF de dígitos verificadores inválidos
- Quando enviado
- Então a resposta é 400

### Cenário: CPF duplicado
- Dado um CPF de outro cliente ativo
- Quando enviado
- Então a resposta é 409

## RN-059 — Prazo e cobrança dos adendos

### Cenário: cobrança do valor do adendo
- Dado um adendo aprovado numa OS com cobrança já paga
- Quando o Billing gera a cobrança
- Então ela é só do valor do adendo, que traz apenas os itens novos, e a cobrança já paga não muda

### Cenário: entrega só com tudo pago
- Dado uma OS Finalizada com o orçamento original pago e um adendo aprovado ainda não pago
- Quando o recepcionista tenta entregar o veículo
- Então a resposta é 409 e a entrega segue bloqueada
- E, quando o adendo é pago, o `PagamentoConfirmado` indica `entregaLiberada = true` (nome proposto) e a entrega é liberada

### Cenário: o Billing informa e a OS apenas aplica
- Dado um pagamento confirmado com adendo aprovado ainda não pago
- Quando o Billing publica `PagamentoConfirmado` com `entregaLiberada = false`
- Então a OS mantém a entrega bloqueada, sem consultar o Billing
- E, com `entregaLiberada = true`, a OS libera a entrega sem recalcular nada

### Cenário: prazo do adendo
- Dado um adendo Pendente
- Quando passam 72 horas sem aprovação
- Então o adendo expira, com as 72 horas contadas da emissão do adendo

### Cenário: o prazo recomeça quando o adendo volta a pendente
- Dado um adendo que voltou de Aprovado a Pendente por recusa de reserva
- Quando o Billing recalcula o prazo
- Então as 72 horas contam do instante da volta, e o adendo só expira se passarem 72 horas desde então sem aprovação (CR-005)

## RN-060 — Administrador aprova compras

### Cenário: administrador aprova
- Dado uma requisição de compra pendente
- Quando o administrador a aprova
- Então ela fica aprovada com quem e quando

### Cenário: almoxarife tenta aprovar
- Dado uma requisição pendente
- Quando o almoxarife tenta aprovar
- Então a resposta é 403 (ele só cria e acompanha)

## RN-061 — Telefone do cliente para o aviso por WhatsApp

### Cenário: cadastro sem telefone
- Dado um cadastro de cliente sem telefone
- Quando o cadastro é enviado
- Então a resposta é 400 (ERR-017, código proposto) e nada é gravado

### Cenário: telefone com 10 ou 11 dígitos, com DDD e sem DDI
- Dado um cadastro de cliente com telefone `1133334444` ou `11987654321`
- Quando o cadastro é enviado
- Então o cliente é criado e o telefone é guardado sem DDI

### Cenário: telefone fora do formato
- Dado um cadastro de cliente com telefone de 9 ou 12 dígitos, com DDI (`5511987654321`), com máscara (`(11) 98765-4321`) ou com letras
- Quando o cadastro é enviado
- Então a resposta é 400 (ERR-017) e nada é gravado

### Cenário: o Billing acrescenta o 55 ao enviar
- Dado um cliente com telefone `11987654321` cadastrado
- Quando o Billing envia o aviso por WhatsApp
- Então a chamada à Evolution API usa o número `5511987654321`

### Cenário: Billing consulta o telefone no Registry
- Dado um orçamento gerado de uma OS cujo cliente tem telefone cadastrado
- Quando o Billing precisa avisar o cliente (RN-028)
- Então o Billing consulta o telefone no Registry, envia o WhatsApp pela Evolution API e não guarda o telefone

### Cenário: número da recepção em configuração
- Dado um pagamento recusado ou expirado
- Quando o Billing avisa a recepção
- Então o aviso vai ao número da recepção definido na configuração do Billing, com o `55` acrescentado ao enviar

### Cenário: telefone do seed do Registry
- Dado o seed `V5` do Registry, com o telefone do cliente definido como número fictício nos dados de teste (proposto: `11999990001`)
- Quando a migration que torna o telefone obrigatório é aplicada
- Então ela termina sem erro e o telefone do seed tem 10 ou 11 dígitos, com DDD e sem DDI (CR-007, PEND-013)

### Cenário: número da recepção fora do formato
- Dado um número da recepção na configuração do Billing que não tem 10 ou 11 dígitos, com DDD e sem DDI
- Quando o Billing carrega a configuração
- Então o número é rejeitado como erro de configuração (validação na inicialização, proposta)

## RN-062 — Login do cliente por CPF e token

### Cenário: CPF ativo recebe token
- Dado um cliente ativo com CPF válido
- Quando informa o CPF na função de login
- Então a função devolve 200 com `access_token`, `token_type` `Bearer` e `expires_in` 900

### Cenário: conteúdo do token
- Dado o token emitido para um cliente ativo
- Quando o token é decodificado
- Então ele é assinado com Ed25519, tem `iss` e `aud` `mekano-api`, `sub` igual ao UUID do cliente, `name` com o nome do cliente, `groups` igual a `["cliente"]`, `jti` e validade de 900 segundos (15 minutos)

### Cenário: perfil do cliente é só cliente
- Dado um cliente ativo cujo cadastro no Registry tem o perfil `cliente` (coluna proposta `PERFIS`)
- Quando a função de login emite o token
- Então o claim `groups` do token é `["cliente"]`: o perfil do cliente é só `cliente`, valor único (RN-062, CR-008)

### Cenário: CPF com máscara
- Dado o CPF `529.982.247-25`
- Quando é informado na função de login
- Então a função remove o que não é dígito antes de validar e de consultar

### Cenário: CPF inexistente
- Dado um CPF válido que não existe no cadastro
- Quando é informado na função de login
- Então a resposta é 401 `AUTHENTICATION_FAILED` e nenhum token é emitido

### Cenário: CPF de cliente inativo
- Dado um cliente inativo
- Quando o CPF é informado na função de login
- Então a resposta é 401 `AUTHENTICATION_FAILED`, igual à do CPF inexistente, e nenhum token é emitido

### Cenário: CPF ausente ou inválido
- Dado um corpo sem CPF, ou com CPF de tamanho errado, dígitos todos iguais ou dígito verificador inválido
- Quando é enviado à função de login
- Então a resposta é 400 (`CPF_REQUIRED` ou `CPF_INVALID`) e nenhum token é emitido

### Cenário: corpo que não é JSON
- Dado um corpo que não é JSON válido
- Quando é enviado à função de login
- Então a resposta é 400 `INVALID_JSON`

### Cenário: dados lidos e credencial
- Dado o login de um cliente
- Quando a função consulta o cadastro
- Então ela recebe do Registry só UUID, nome, status e perfil, pela **API interna do Registry**, autenticada com o token de serviço `service:auth` (CR-011, ADR-025), sem acessar o banco (CR-011)

### Cenário: perfil do cliente não é editável
- Dado o cadastro de clientes do Registry
- Quando se tenta gravar um perfil diferente de `cliente` (por API ou direto na coluna)
- Então a gravação é recusada: a API de cliente não expõe o perfil e a coluna aceita só o valor `cliente` (CHECK de valor único); nenhum perfil de equipe chega a um token de cliente (RN-062, CR-008)

### Cenário: cliente comum não obtém perfil de equipe
- Dado um cliente ativo qualquer
- Quando ele faz login por CPF
- Então o token traz só `cliente` em `groups`, e os serviços recusam (403) as rotas restritas à equipe (RN-046)

### Cenário: nada sensível em log
- Dado qualquer chamada ao login
- Quando a função registra o que fez
- Então CPF, token e chave não aparecem nos logs, e a resposta traz `cache-control: no-store`

### Cenário: rota pública do login
- Dado o gateway do Mekano-Serverless
- Quando um cliente chama `POST /auth/token` com um CPF ativo
- Então a função responde como nos cenários acima; a rota `POST /api/auth/token` não é publicada (ADR-020, PEND-011, CR-007)

## RN-063 — Tokens de equipe e de serviço

### Cenário: mesma chave e mesmo emissor
- Dado um token de equipe ou de serviço emitido pela função de login
- Quando um serviço o valida com a chave pública compartilhada
- Então a validação passa com o mesmo emissor (`mekano-api`) e a mesma chave dos tokens de cliente

### Cenário: token de equipe
- Dado um integrante da equipe (mecânico, recepção, almoxarife ou administrador) autenticado na função
- Quando a função emite o token
- Então o token leva o perfil da pessoa e os serviços aplicam a matriz de perfis (`SECURITY.md` §2)

### Cenário: token de serviço
- Dado um serviço (por exemplo, o Execution) autenticado na função
- Quando a função emite o token
- Então o token leva o perfil `service:<nome>` e o serviço de destino aceita só o papel correspondente

### Cenário: equipe entra com usuário e senha cadastrados no Registry
- Dado um integrante da equipe com usuário ativo e senha cadastrados no Registry
- Quando informa o usuário e a senha corretos na rota de equipe (proposta: `POST /auth/token/equipe`)
- Então a função devolve 200 com `access_token`, `token_type` `Bearer` e `expires_in`, e o token leva o perfil cadastrado do usuário (CR-007, PEND-009)

### Cenário: senha errada, usuário inexistente ou inativo
- Dado um usuário inexistente, um usuário inativo ou uma senha errada
- Quando são informados na rota de equipe
- Então a resposta é 401 `AUTHENTICATION_FAILED`, igual nos três casos, e nenhum token é emitido

### Cenário: senha guardada só como hash
- Dado o cadastro de usuários da equipe no Registry
- Quando se inspeciona o que é guardado da senha
- Então só o hash está gravado, nunca a senha em claro, e a senha não aparece em log nem em resposta

### Cenário: serviço entra com identificador e segredo do Secrets Manager
- Dado um serviço (por exemplo, o Execution) com identificador e segredo guardados no Secrets Manager
- Quando informa o identificador e o segredo corretos na rota de serviço (proposta: `POST /auth/token/servico`)
- Então a função devolve 200 com o token, que leva o perfil `service:<nome>` do serviço (CR-007, PEND-009)

### Cenário: identificador ou segredo inválidos
- Dado um identificador desconhecido ou um segredo errado
- Quando são informados na rota de serviço
- Então a resposta é 401 `AUTHENTICATION_FAILED`, igual nos dois casos, e nenhum token é emitido

### Cenário: administrador cadastra usuário da equipe
- Dado um administrador autenticado
- Quando ele cadastra um usuário da equipe (usuário, nome, senha e perfil) no Registry (rota proposta `POST /usuarios-equipe`)
- Então a resposta é 201, o usuário fica ativo, só o hash da senha é gravado e a resposta não devolve a senha (CR-008, ADR-003)

### Cenário: só o administrador cadastra a equipe
- Dado um usuário autenticado que não é administrador (recepção, mecânico, almoxarife ou cliente)
- Quando ele tenta cadastrar um usuário da equipe
- Então a resposta é 403 e nada é gravado (ERR-081, proposto)

### Cenário: usuário da equipe duplicado
- Dado um usuário da equipe ativo com o nome `maria`
- Quando o administrador cadastra outro usuário `maria`
- Então a resposta é 409 (ERR-080, proposto) e nada é gravado

### Cenário: dados do usuário da equipe inválidos
- Dado um cadastro de usuário da equipe sem senha ou com perfil fora de recepcionista, mecânico, almoxarife e administrador
- Quando o administrador envia
- Então a resposta é 400 (ERR-018, proposto) e nada é gravado

### Cenário: primeiro administrador vem do seed
- Dado o Registry recém-implantado, com o seed (ADR-003)
- Quando se consulta o cadastro da equipe
- Então existe um administrador ativo, com a senha guardada só como hash, que permite entrar e cadastrar os demais (CR-008)

### Cenário: login lê a tabela de usuários da equipe
- Dado o login de um integrante da equipe
- Quando a função consulta o cadastro
- Então quem confere usuário e senha é o Registry, pela **API interna do Registry**, autenticada com o token de serviço `service:auth` (CR-011, ADR-025), e o hash da senha não sai dele (CR-011)

### Cenário: segredo de serviço fora do repositório
- Dado o repositório do Mekano-Serverless e o ambiente implantado
- Quando se procura o segredo de um serviço
- Então ele existe só no Secrets Manager e nunca versionado nem em log
## RN-064 — Limite de tentativas de login

> Detalhamento proposto pela CR-008 (`API_CONTRACTS.md` §10.4, `DATA_MODEL.md` §2.6, `SECURITY.md` §1.4); resposta `429` e armazenamento são propostas, não decisão do operador.

### Cenário: 5 tentativas erradas do mesmo CPF bloqueiam por 15 minutos
- Dado um CPF com 4 tentativas erradas de login
- Quando a 5ª tentativa errada chega à função de login
- Então a função responde `401 AUTHENTICATION_FAILED` a essa tentativa e bloqueia novas tentativas desse CPF por 15 minutos

### Cenário: tentativa durante o bloqueio é recusada
- Dado um CPF bloqueado
- Quando chega uma nova tentativa, inclusive com o CPF de cliente ativo e correto
- Então a função recusa com `429` e `Retry-After` (ERR-079, proposto), sem consultar o Registry nem emitir token

### Cenário: 5 tentativas erradas do mesmo usuário da equipe
- Dado um usuário da equipe com 5 tentativas erradas de senha
- Quando chega a próxima tentativa, mesmo com a senha correta
- Então ela é recusada (`429`, ERR-079) durante 15 minutos e nenhum token é emitido

### Cenário: 5 tentativas erradas da mesma origem
- Dado uma origem com 5 tentativas erradas, em CPFs ou usuários diferentes
- Quando chega nova tentativa dessa origem
- Então ela é recusada por 15 minutos, mesmo para um CPF ou usuário que ainda não foi bloqueado

### Cenário: bloqueio termina após 15 minutos
- Dado um CPF bloqueado há 15 minutos ou mais
- Quando o cliente ativo informa o CPF correto
- Então a função emite o token (200) e o contador volta a zero

### Cenário: login correto antes do limite zera o contador
- Dado um CPF com 3 tentativas erradas
- Quando o cliente ativo informa o CPF correto
- Então o token é emitido e o contador do CPF volta a zero

### Cenário: tentativas contam também para CPF inexistente
- Dado um CPF válido que não existe no cadastro
- Quando 5 tentativas com esse CPF falham
- Então ele também é bloqueado, e a resposta é igual à de um CPF existente (não revela se o CPF existe)

### Cenário: erro de formato não conta como tentativa
- Dado um corpo sem CPF, com CPF inválido ou que não é JSON
- Quando chega 5 vezes à função
- Então as respostas são `400` e o CPF não é bloqueado (proposto)

### Cenário: nada sensível guardado ou registrado
- Dado o contador de tentativas
- Quando se inspeciona a tabela e os logs
- Então CPF e usuário aparecem só como hash, nunca em claro, e o bloqueio gera log e métrica sem dado pessoal
