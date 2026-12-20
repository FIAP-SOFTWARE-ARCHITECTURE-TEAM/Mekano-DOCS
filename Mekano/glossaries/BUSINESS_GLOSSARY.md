# Glossário de Negócio — Mekano

> Termos do negócio da oficina, em linguagem de negócio. Derivado de REQUIREMENTS.md §4 e das RNs.

## Ordem de Serviço (OS)

Registro central de um atendimento. Passa por Recebida, Em diagnóstico, Aguardando aprovação, Aguardando execução, Em execução, Finalizada e Entregue, e pode ser Cancelada antes de Finalizada. Uma OS cancelada também pode ser entregue quando o veículo volta ao cliente, mesmo sem pagamento liberado, porque o cliente pode ter recusado o orçamento e o veículo deve ser devolvido a ele.

## Orçamento

Valor calculado a partir dos serviços e das peças do diagnóstico e enviado ao cliente para aprovação. Vale por 72 horas; sem resposta, expira e a OS é cancelada. Se o estoque recusar a reserva das peças depois da aprovação, o orçamento aprovado é cancelado e substituído por um novo, e as 72 horas recomeçam; o orçamento cancelado e substituído não cancela a OS.

## Adendo de orçamento

Novo orçamento emitido quando a manutenção encontra outro problema durante o serviço. O mecânico pede e o Billing emite; ele traz só os itens novos e vale por 72 horas a partir da emissão. Se o cliente aprova, a OS ganha o novo escopo e o cliente paga só o valor do adendo; se recusa ou deixa vencer, o item é descartado e a OS segue como estava. Cada item da OS guarda de qual orçamento ou adendo veio, e é por isso que os itens de um adendo recusado saem da OS. Se o estoque recusar a reserva das peças de um adendo aprovado, ele volta a aguardar aprovação e as 72 horas recomeçam a contar dessa volta.

## Aprovação do orçamento

Decisão do cliente de aceitar o orçamento. Ao aprovar, as peças ficam reservadas; se faltar peça, a aprovação continua e o sistema pede a compra.

## Reprovação do orçamento

Decisão do cliente de recusar o orçamento. Ele pode, se quiser, dizer o motivo; a OS é cancelada.

## Pagamento

Valor pago pelo cliente pelo Mercado Pago, cobrado quando a OS é finalizada. Só o pagamento aprovado libera a entrega do veículo; pagamento "em análise" ainda não libera. A recepção também opera o pagamento manual. Se o cliente pagar duas vezes, o excesso é devolvido.

## Estorno

Devolução de um pagamento ao cliente. Se ocorre antes da entrega do veículo, a entrega volta a ficar bloqueada até novo pagamento.

## Fila de execução

Lista das OS a atender, na ordem: em execução, aguardando execução, aguardando aprovação, em diagnóstico e recebidas. Dentro de cada status vale a prioridade manual (0 a 9, em que 9 é a mais alta) e, depois, a mais antiga primeiro; a OS que volta à fila depois de uma nova aprovação conta como chegada no momento em que volta, mantendo a prioridade manual. Não mostra OS já finalizadas ou entregues, nem as que estão com a finalização solicitada ou com falha na finalização.

## Aguardando execução

Status da OS depois que o cliente aprova o orçamento e antes de o mecânico iniciar o reparo. Fica logo abaixo de Em execução na fila.

## Aguardando pagamento

Situação da **entrega** (não é status da OS): a entrega do veículo fica bloqueada até o pagamento ser aprovado. Também vale quando o pagamento é recusado ou expira e enquanto houver adendo aprovado ainda não pago: a entrega só é liberada com o orçamento original e todos os adendos aprovados pagos. Não vale para a OS cancelada, que pode ser entregue sem pagamento.

## Prioridade manual

Número de 0 a 9 que a equipe define para destacar uma OS dentro do mesmo status da fila, antes de comparar pela data. O 9 é a prioridade mais alta.

## Pausa da execução

Parada temporária do conserto, controlada só pela equipe de execução. A OS não é avisada, e o tempo parado conta no tempo médio de execução.

## Peça

Componente físico do estoque, com saldo, reserva e estoque mínimo. A peça inativa não pode ser movimentada.

## Reserva de peças

Separação das peças necessárias a uma OS no momento da aprovação. A baixa definitiva acontece quando a OS é finalizada, e a reserva é liberada se a OS é cancelada. Se o estoque recusar a reserva porque a peça não existe ou está inativa, a OS volta a Aguardando aprovação, o orçamento é refeito e a oficina tira a OS da fila de execução até o cliente aprovar de novo. Se a recusa vier da reserva de um adendo com a OS Em execução, a OS continua Em execução e só o adendo volta a aguardar aprovação. Se a cobrança falhar e a OS voltar, a baixa é desfeita e as peças voltam a ficar reservadas.

## Reserva pendente

Reserva de uma peça que ainda não tem saldo. A aprovação do orçamento continua, o estoque guarda a reserva como pendente e uma requisição de compra é aberta pela quantidade que falta. Não é a mesma coisa que a reserva recusada: a pendente é aceita e espera o estoque chegar; a recusada acontece quando a peça não existe ou está inativa, e faz o orçamento ser refeito.

## Estoque mínimo

Quantidade abaixo da qual o sistema abre automaticamente uma solicitação de compra. Quem define e altera o mínimo é o almoxarife. Enquanto houver uma solicitação pendente por estoque mínimo para a peça (aberta ou enviada), o sistema não abre outra.

## Requisição (solicitação) de compra

Pedido de reposição de peças, com no máximo 100 itens. O almoxarife cria e acompanha; só o administrador aprova. Aberta ou enviada conta como pendente. Passa de pendente a aprovada e, ao registrar a nota fiscal que confere, a recebida.

## Nota fiscal de entrada

Documento que registra a compra recebida e credita o estoque. Informa o nome do fornecedor (sem CNPJ), deve bater com a soma dos itens e só pode haver uma ativa por requisição.

## Cliente

Sempre pessoa física, identificada por CPF; o produto não trata cliente pessoa jurídica nem CNPJ (ADR-016). CPF válido e único entre clientes ativos, e telefone obrigatório. Só o administrador corrige o CPF. O cliente faz login por CPF.

## Veículo

Automóvel do cliente. Só pode ser usado em OS do próprio dono; se o cliente é inativado, seus veículos também são.

## Recepcionista

Quem abre a OS, cadastra cliente e veículo, cancela a OS antes de Finalizada, opera o pagamento manual e entrega o veículo.

## Mecânico

Quem executa os serviços, pede adendos de orçamento e pode cancelar a OS antes de Finalizada. Não finaliza a OS diretamente.

## Almoxarife

Responsável por peças, estoque, baixas manuais e requisições de compra.

## Administrador

Perfil que corrige o CPF do cliente e aprova as compras. Também faz tudo o que o mecânico, a recepção e o almoxarife fazem, exceto a baixa manual de estoque, que é só do almoxarife. Não existe perfil financeiro.

## Aviso ao cliente

Mensagem de WhatsApp, enviada pelo Billing pela Evolution API, ao cliente quando o orçamento é gerado, aprovado ou expira, ou quando o pagamento é confirmado. A recepção também recebe WhatsApp quando um pagamento é recusado ou expira. Não há aviso por e-mail. Se o envio falhar, o que aconteceu no negócio não é desfeito: o Billing registra o aviso, tenta enviar de novo até 3 vezes, depois de 1, 5 e 15 minutos, e, se a falha continuar, gera um alerta.

## Falha na cobrança

Quando a cobrança automática não consegue ser feita ao finalizar a OS. A OS volta ao estado anterior (Em execução), a baixa de peças é desfeita e a execução volta a Em reparo, para ser tratada de novo.

## Telefone do cliente

Número de contato do cliente, obrigatório no cadastro (RN-061). É por ele que o aviso por WhatsApp chega ao cliente. O Billing consulta o telefone no cadastro na hora de avisar e não o guarda. O número de WhatsApp da recepção é uma configuração do Billing. O telefone, do cliente e da recepção, tem 10 ou 11 dígitos, com DDD e sem DDI (por exemplo, 11987654321); o sistema acrescenta o 55 ao enviar, e um número fora desse formato é recusado.

## Login

Entrada do cliente pelo CPF (RN-062). Só pessoa física faz login. O sistema confere o CPF no cadastro e, se o cliente está ativo, libera um acesso de curta duração (15 minutos). CPF inexistente e cliente inativo recebem a mesma recusa. **O cliente tem sempre o mesmo perfil, "cliente", que ninguém pode alterar** (CR-008). A equipe (mecânico, recepção, almoxarife e administrador) e os serviços recebem o acesso pela mesma função: a equipe entra com usuário e senha cadastrados no Registry **pelo administrador** (o primeiro administrador já vem cadastrado na implantação), e cada serviço com um identificador e um segredo guardados no Secrets Manager (RN-063). **Depois de 5 tentativas erradas para o mesmo CPF ou usuário, ou vindas da mesma origem, novas tentativas ficam bloqueadas por 15 minutos** (RN-064).

## Observabilidade

Acompanhamento do funcionamento dos 5 serviços (OS, Billing, Execution, Registry e Supplies) por painéis e alertas, para a equipe saber quando algo falha (RN-056). O acesso aos painéis é restrito, a senha fica guardada fora do código e métricas e logs são guardados por 7 dias (CR-008).
