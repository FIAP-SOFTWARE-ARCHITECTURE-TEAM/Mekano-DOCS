---
project: Mekano
module: traceability
audience: [technical]
status: draft
---

# Traceability Matrix — Mekano

> **Last updated:** 20/12/2026
> **Atualização:** delta da CR-008 (`meetings/2026-12-19-12.md`: respostas às dúvidas técnicas do fechamento; RN-028, RN-050, RN-052, RN-056, RN-062 e RN-063 ajustadas e RN-064 nova; ADR-021 ajusta a ADR-019: rede e cluster compartilhados, criados pelo repositório da OS; perfil do cliente só `cliente`; cadastro da equipe pelo administrador e primeiro administrador no seed; gate do repositório de observabilidade sem 80%; Grafana corrigido e retenção de 7 dias; schema próprio da Evolution API no banco do Billing; limite de tentativas de login), sobre o delta da CR-007 (`meetings/2026-12-19-11.md`: PEND-009 a PEND-014 resolvidas; ADR-019, infraestrutura por serviço, e ADR-020, rota `POST /auth/token` e perfis lidos do cadastro do cliente; RN-013, RN-028, RN-050, RN-052, RN-053, RN-062 e RN-063 aplicadas aos downstreams; `POST /internal/estoque/movimentos` mantido para uso operacional, sem mudança de RN), sobre o delta da CR-006 (`meetings/2026-12-19-10.md`: login por CPF e tokens de equipe e de serviço no escopo, RN-062 e RN-063 novas; RN-046 e RN-056 alteradas; ADR-017 substitui a ADR-001 e ADR-018 amplia a ADR-012; PEND-009 e PEND-010 abertas; RN-050 e RN-051 com a resposta 7), sobre o delta da CR-005 (respostas às 5 premissas e às 3 dúvidas de `meetings/2026-12-19-09.md`: RN-003, RN-013, RN-018, RN-020, RN-028, RN-038 e RN-043 aplicadas aos downstreams, e RN-031 como decisão técnica de índice, sem RN nova), sobre o delta da CR-004 (respostas às 6 dúvidas de `meetings/2026-12-19-08.md`: RN-028, RN-043, RN-046, RN-059 e RN-061 aplicadas aos downstreams), sobre o delta da CR-003, da ADR-016 (que substitui a ADR-015) e da RN-061 e sobre o da CR-002.
> **Fonte:** `REQUIREMENTS.md` (RN-001 a RN-064, todas `draft`), downstreams em `specs/` e `glossaries/`. Verificação por leitura dos documentos: ✅ = o documento trata a RN de forma substantiva (não apenas a cita); — = **não aplicável**, com justificativa na seção 2.

---

## 1. RN vs Downstreams

Colunas: DATA_MODEL (DM), API_CONTRACTS (API), ERROR_CATALOG (ERR), ARCHITECTURE (ARQ), SECURITY (SEG), ACCEPTANCE_CRITERIA (AC). UI_SPEC não se aplica a nenhuma RN (ADR-006, produto sem front-end; justificativa em `specs/ARCHITECTURE.md` §10).

| RN | Descrição | DM | API | ERR | ARQ | SEG | AC | UI_SPEC | Status |
|---|---|---|---|---|---|---|---|---|---|
| RN-001 | Cancelamento antes de Finalizada | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-002 | OS Finalizada não é cancelada | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-003 | Cancelada pode virar Entregue | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-005: a Cancelada vai a Entregue mesmo com `statusEntrega = NAO_LIBERADA`, sem 409; ERR-053 não vale para ela) |
| RN-004 | Compensação ao cancelar em execução | ✅ | ✅ | — | ✅ | — | ✅ | — | complete |
| RN-005 | Veículo pertence ao cliente da OS | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-006 | Autor de cada mudança de status | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-007 | Execução finaliza a OS | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-008 | Reenvio seguro do evento de finalização | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-009 | Cancelamento encerra a execução | — | ✅ | — | ✅ | — | ✅ | — | complete |
| RN-010 | Falha parcial em peças desfaz itens | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-011 | Aprovação sem saldo abre solicitação de compra | ✅ | ✅ | — | ✅ | — | ✅ | — | complete (CR-002) |
| RN-012 | OS consome orçamento gerado e expõe detalhamento | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-013 | Ordem da fila de execução | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-002; direção da prioridade em aberto; CR-005: `ENTROU_EM` da fila recriada é o instante novo, com a prioridade manual mantida) |
| RN-014 | Falha na cobrança reverte a finalização | ✅ | ✅ | — | ✅ | — | ✅ | — | complete (CR-001, CR-002) |
| RN-015 | Aprovação simulada só em desenvolvimento | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-016 | Orçamento gerado a partir do diagnóstico | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-017 | Expiração do orçamento em 72 horas | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-018 | Um orçamento vigente por OS | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | complete (CR-005: o orçamento cancelado e substituído não gera evento para a OS) |
| RN-019 | Motivo opcional na reprovação | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-020 | Adendos de orçamento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-005: `os_itens.ORCAMENTO_ORIGEM_UUID`, nome proposto; a OS retira os itens de um adendo recusado por essa referência) |
| RN-021 | Valor unitário maior que zero | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-022 | Pagamento aprovado libera a OS | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-002: libera a entrega; CR-003, RN-059: só com tudo pago) |
| RN-023 | Pagamento duplicado é estornado | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | complete |
| RN-024 | Pagamento recusado ou expirado | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-025 | Novo pedido de pagamento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-026 | Estorno bloqueia a entrega | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | complete |
| RN-027 | Webhook exige assinatura válida | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-028 | Avisos ao cliente | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete (CR-002, CR-003: aviso por WhatsApp pela Evolution API, enviado pelo Billing; CR-004: falha de envio registra, reenvia e alerta, `avisos_whatsapp` proposta, DM §2.2.7, ARQ §5.5; CR-005: até 3 reenvios, após 1, 5 e 15 minutos, depois alerta) ; **CR-008:** a Evolution API usa schema próprio no banco do Billing (DM §2.2.8, ARQ §6.2 e §9.1 item 55, AC bloco RN-028) |
| RN-029 | Eventos entre Billing e OS | — | ✅ | — | ✅ | — | ✅ | — | complete |
| RN-030 | Cliente pessoa física | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete (CR-003, ADR-016: só CPF; sem ERR própria, coberta pela RN-058) |
| RN-031 | Exclusão bloqueada com OS não encerrada | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-005, decisão técnica sem RN nova: índice sobre `os_itens.REFERENCIA_UUID` para a consulta de OS não encerradas por peça; DM §2.1.2) |
| RN-032 | Inativação em cascata | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-033 | Consulta de registro inativo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-034 | Correção de CPF por administrador | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-002, CR-003: só CPF) |
| RN-035 | Endereço com número e bairro opcionais | ✅ | ✅ | — | ✅ | — | ✅ | — | complete |
| RN-036 | Baixa e liberação por eventos da OS | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-037 | Baixa manual só pelo almoxarife | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-038 | Solicitação de compra abaixo do mínimo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-005: não abre outra havendo pendente, `ABERTA` ou `ENVIADA`; índice único parcial e `PECA_UUID` propostos, DM §2.4.3; ERR-069 proposto) |
| RN-039 | Perfil almoxarife | — | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-040 | Uma nota fiscal ativa por requisição | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-041 | Conferência da nota fiscal | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-003: fornecedor sem CNPJ) |
| RN-042 | Cancelar nota fiscal sem saldo negativo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-043 | Peça validada no Registry | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-003: recusa de reserva devolve a OS a Aguardando aprovação; CR-004: o Billing cancela o orçamento aprovado e gera outro com 72 h, o Execution tira a OS da fila e a recria na reaprovação, e na recusa de adendo com a OS Em execução só o adendo volta a pendente; `RefazerOrcamentoSolicitado` e status `CANCELADO` propostos; CR-005: o prazo de 72 h do adendo recomeça ao voltar a pendente e o Execution recria a OS com `ENTROU_EM` novo) |
| RN-044 | Requisição de compra pela OS e aprovação | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-002, CR-003: aberta ou enviada = pendente) |
| RN-045 | Limite de 100 itens por requisição | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | complete |
| RN-046 | Autenticação, perfis e token de serviço | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-002, CR-003: administrador herda exceto baixa manual; status do cliente só da própria OS, da equipe qualquer; login só por CPF; CR-004: o almoxarife consulta o status de qualquer OS; CR-006: os tokens vêm da função de login do Mekano-Serverless, com os claims que o código emite, sem `clienteUuid` nem perfil `CLIENTE`; ver RN-062 e RN-063) |
| RN-047 | Mensagem inválida vai à fila de erros | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-048 | Alerta de falha de processamento | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete |
| RN-049 | Saga coreografada | — | ✅ | — | ✅ | — | ✅ | — | complete |
| RN-050 | Infraestrutura e deploy por serviço | — | — | — | ✅ | ✅ | ✅ | — | complete (CR-006, resposta 7: cada repositório de serviço tem a sua infra; a do Execution é criada no repositório do Execution; CR-007, ADR-019, PEND-010: cada serviço provisiona toda a sua infra e banco, inclusive rede e cluster; `mekano-shared-infra`, K8s e Database só referência e histórico; ARQ §6, §7, §9.1 itens 41 e 44; risco da role OIDC em SEG §6; rede e cluster por serviço em ARQ §9.2 item 16) ; **CR-008, ADR-021 (ajusta a ADR-019):** rede e cluster compartilhados, criados pelo repositório da OS; os outros 4 serviços fazem deploy nele com namespace, banco e pipeline próprios; shared-infra e repositórios arquivados só referência; ARQ §1, §6, §7, §8 e §9.1 item 56, SEG §6, AC bloco RN-050; a dúvida de ARQ §9.2 item 16 está resolvida |
| RN-051 | Banco próprio, SQL e NoSQL | ✅ | ✅ | — | ✅ | — | ✅ | — | complete (CR-006: banco próprio por serviço; única exceção, a leitura do login no Registry, DM §2.3.4) |
| RN-052 | Cobertura mínima de 80% | — | — | — | ✅ | — | ✅ | — | complete (CR-007: vale também para o Mekano-Serverless e o repositório de observabilidade; TEST_STRATEGY §1.2, §1.3, §4, §6; o que medir no repositório de observabilidade: ponto aberto, ARQ §9.2 item 13) ; **CR-008:** no repositório de observabilidade o gate é `terraform validate`, formatação, lint e Sonar, sem 80% (ARQ §6 e §9.1 item 53, AC bloco RN-052, TEST_STRATEGY L-04 resolvida); a dúvida de ARQ §9.2 item 13 está resolvida |
| RN-053 | SonarCloud no CI | — | — | — | ✅ | — | ✅ | — | complete (CR-007: vale também para o Mekano-Serverless e o repositório de observabilidade; ARQ §6; TEST_STRATEGY §4) |
| RN-054 | BDD no fluxo de pagamento | — | — | — | ✅ | — | ✅ | — | complete |
| RN-055 | Proteção da main | — | — | — | ✅ | — | ✅ | — | complete |
| RN-056 | Observabilidade | — | ✅ | — | ✅ | ✅ | ✅ | — | complete (CR-006: Prometheus, Grafana, Loki e Alloy monitoram os 5 serviços, com painéis, alertas e correlation id; estado atual como divergência em ARQ §6.1; riscos em SEG §6) ; **CR-008:** senha do Grafana em segredo fora do repositório, senha exposta trocada, acesso restrito e retenção de 7 dias no Prometheus e no Loki (ARQ §6.1 e §9.1 item 54, SEG §3, §5 e §6, AC bloco RN-056); a dúvida de ARQ §9.2 item 15 está resolvida |
| RN-057 | Pausa da execução é interna | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-058 | CPF válido e único | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | complete (CR-003: sem CNPJ; ERR-006 e ERR-050) |
| RN-059 | Prazo e cobrança dos adendos | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | complete (CR-002, CR-003: entrega só com original e todos os adendos aprovados pagos, ERR-053; CR-004: o Billing informa `entregaLiberada` no pagamento confirmado e a OS apenas aplica; nome proposto; CR-005: o prazo de 72 h do adendo recomeça quando ele volta a pendente) |
| RN-060 | Administrador aprova compras | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete |
| RN-062 | Login do cliente por CPF e token | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | complete (CR-006, ADR-017, ADR-018: função de login do Mekano-Serverless no escopo; contrato do token em SEG §1.1; leitura do cadastro de clientes do Registry em DM §2.3.4, sem tabela nova; função em API §10.1; divergências do código D-60 a D-63 em ARQ §8; CR-007, ADR-020, PEND-011: rota `POST /auth/token` decidida; **CR-008: o perfil do cliente é só `cliente`, valor único e não editável**; coluna `PERFIS` (proposta) com CHECK de valor único e sem API de alteração em DM §2.3.1 e §2.3.4; `groups` sempre `["cliente"]` em SEG §1.1; risco de elevação por perfil removido de SEG §6; ARQ §9.1 item 51; a lacuna de ARQ §9.2 item 12 está resolvida) |
| RN-063 | Tokens de equipe e de serviço | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-006: a mesma função emite os tokens, API §10.2, SEG §1.2; CR-007, PEND-009: equipe com usuário e senha no Registry, tabela `usuarios_equipe` proposta em DM §2.3.5 com senha só como hash, e serviços com identificador e segredo no Secrets Manager; rotas e campos propostos em API §10.2; **CR-008: o administrador cadastra a equipe** (`POST /usuarios-equipe`, proposto, API §4.11; ERR-018, ERR-080 e ERR-081 propostos), **o primeiro administrador nasce do seed** (ADR-003) e **a função de login lê `usuarios_equipe` com a mesma credencial somente leitura, estendendo a exceção da ADR-012** (DM §2.3.5, SEG §1.2, ARQ §9.1 item 52); troca de senha, edição e inativação seguem sem decisão: ARQ §9.2 item 18) |
| RN-064 | Limite de tentativas de login | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (CR-008, `meetings/2026-12-19-12.md`: 5 tentativas erradas, bloqueio de 15 minutos, por CPF ou usuário e por origem; DM §2.6 (`login_tentativas`, DynamoDB da função, proposto), API §10.4 (`429` proposto), ERR-079 proposto, ARQ §9.1 item 57 e §9.2 item 17, SEG §1.4 e §6 (risco resolvido), AC bloco RN-064; interpretações propostas a confirmar) |
| RN-061 | Telefone do cliente para o aviso por WhatsApp | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | complete (DM §2.3.1 e §2.2.1; API §4.1 e §6.6; ERR-017 proposto e ajustado pela CR-004; ARQ §9.1 itens 22 e 26; SEG §3; AC bloco RN-061; CR-004: 10 ou 11 dígitos, DDD, sem DDI, `55` ao enviar, CHECK e 400 fora do formato, também para o número da recepção; CR-007, PEND-013: telefone do seed `V5` é número fictício a definir nos dados de teste, com sugestão proposta `11999990001`, DM §2.3.3) |

**Legenda:** ✅ coberto; — não aplicável (justificativa na seção 2); nenhuma célula ❌ (gap) em RN aplicável. As perguntas da primeira tradução foram respondidas (CR-002, CR-003, ADR-016) e estão em `specs/ARCHITECTURE.md` §9.1; os pontos ainda em aberto estão em §9.2 (a §9.3 aponta as dúvidas novas da CR-007 e da CR-008).

---

## 2. Justificativas de N/A (células "—")

| Tipo de célula | RNs | Justificativa |
|---|---|---|
| UI_SPEC (todas) | RN-001 a RN-064 | Produto sem front-end (ADR-006); `UI_SPEC.md` não gerado |
| DATA_MODEL | RN-009, RN-010, RN-015, RN-027, RN-029, RN-039, RN-046, RN-049, RN-050, RN-052 a RN-056 | Regra comportamental, de segurança ou de processo de engenharia, sem coluna nem tabela própria (RN-009 e RN-010 só mudam estado e usam tabelas já descritas) |
| API_CONTRACTS | RN-050, RN-052 a RN-055 | Pipeline, infraestrutura e qualidade, sem contrato de API |
| ERROR_CATALOG | RN-062 (a recusa do login é a resposta uniforme `401 AUTHENTICATION_FAILED` de `SECURITY.md` §1.1, sem código ERR próprio; RN-063 e RN-064 têm ERR-018, ERR-079, ERR-080 e ERR-081, propostos na CR-008), RN-004, RN-006 a RN-009, RN-030 (a RN-030 não tem erro próprio: o cadastro só com CPF é validado pela RN-058, ERR-006 e ERR-050, e ERR-007, 008, 009 e 016 foram retirados pela CR-003/ADR-016), RN-011, RN-012, RN-014, RN-016, RN-019, RN-024, RN-028, RN-029, RN-035, RN-036, RN-039, RN-048 a RN-056 | Regra que não gera resposta de erro própria (efeito por evento, compensação, regra de processo) ou cujo erro está catalogado sob outra RN (ex.: adendo sob RN-020) |
| SECURITY | RN-004, RN-009, RN-011, RN-014, RN-018, RN-023, RN-026, RN-029, RN-035, RN-045, RN-049 a RN-055, RN-058, RN-059 | Sem implicação de perfil nem de dado sensível além da matriz geral (RN-046) |
| ARCHITECTURE | nenhuma | Todas as RNs têm destino em `ARCHITECTURE.md` |

**RNs sem destino técnico:** nenhuma. **RNs com N/A relevante em API_CONTRACTS ou DATA_MODEL:** RN-050, RN-052 a RN-055 (processo de engenharia: destino único em `ARCHITECTURE.md` §6 e critério em `ACCEPTANCE_CRITERIA.md`).

---

## 3. Detected Gaps

| RN | Missing downstream | Impact |
|---|---|---|
Nenhuma RN sem destino. Pontos ainda em aberto (`specs/ARCHITECTURE.md` §9.2):

| RN | Ponto em aberto | Impacto |
|---|---|---|
| RN-062 | _(resolvido pela CR-008)_ Perfis no cadastro do cliente: o perfil é só `cliente`, valor único e não editável | Sem lacuna; sem risco de privilégio por perfil (ARQ §9.1 item 51, §9.2 item 12) |
| RN-052 | _(resolvido pela CR-008)_ Repositório de observabilidade: gate é `terraform validate`, formatação, lint e Sonar, sem 80% | Sem lacuna (ARQ §9.1 item 53, §9.2 item 13) |
| RN-063 | _(resolvido em parte pela CR-008)_ O administrador cadastra, o primeiro administrador nasce do seed e a leitura de `usuarios_equipe` estende a exceção da ADR-012. **Em aberto:** troca e recuperação de senha, edição e inativação de usuários da equipe | Define a manutenção da tabela `usuarios_equipe` (ARQ §9.2 item 18) |
| RN-064 | Interpretações do limite de tentativas (contadores independentes, `429` ou `401`, serviço só por origem, armazenamento em DynamoDB da função) e riscos de NAT e de bloqueio do CPF de terceiros | Propostas na CR-008, a confirmar (ARQ §9.2 item 17) |
| RN-050 | Função de login e observabilidade dependem da rede e do cluster da OS? (interpretação: sim) | Amplia o acoplamento de ordem da ADR-021 (ARQ §9.2 item 19) |
| RN-056 | _(resolvido pela CR-008)_ Senha do Grafana em segredo, senha exposta trocada, acesso restrito e retenção de 7 dias. Como restringir o acesso e rotacionar: decisão da task | Sem lacuna de requisito (ARQ §9.1 item 54, §9.2 item 15) |
| RN-050 | _(resolvido pela CR-008, ADR-021)_ Rede e cluster compartilhados, criados pelo repositório da OS | Sem lacuna; acopla a ordem de implantação (ARQ §9.1 item 56, §9.2 item 16) |

**Resolvidos pela CR-007** (`ARCHITECTURE.md` §9.1 itens 43 a 50; itens 1, 3, 5 a 11 da §9.2 retirados sem renumerar): direção da prioridade e estados de finalização fora da fila (RN-013, PEND-012); autenticação da equipe e dos serviços (RN-063, PEND-009); rota do login `POST /auth/token` (RN-062, PEND-011); papel do `mekano-shared-infra` e dos repositórios arquivados (RN-050, PEND-010, ADR-019); telefone do seed e Evolution API no Billing (RN-028, RN-061, PEND-013); `POST /internal/estoque/movimentos` mantido para uso operacional do almoxarife (RN-037, PEND-014a); perfis lidos do cadastro (ADR-020, PEND-014b; a lacuna da coluna segue acima). Cobertura e SonarCloud valem também para o Mekano-Serverless e a observabilidade (RN-052, RN-053).

**Resolvidos pela CR-008** (`ARCHITECTURE.md` §9.1 itens 51 a 57; itens 12 a 16 da §9.2 resolvidos sem renumerar): perfil do cliente só `cliente` (RN-062); cadastro da equipe pelo administrador, primeiro administrador no seed e leitura de `usuarios_equipe` pela função de login (RN-063); gate do repositório de observabilidade (RN-052); Grafana e retenção de 7 dias (RN-056); schema da Evolution API no banco do Billing (RN-028); rede e cluster da OS compartilhados (RN-050, ADR-021); limite de tentativas de login (RN-064, nova).

A CR-006 decidiu os claims do JWT do cliente (os que o código emite, `ARCHITECTURE.md` §9.1 itens 37 a 42) e abriu a PEND-009 e a PEND-010 (resolvidas pela CR-007); o item 2 da §9.2 foi retirado sem renumerar.

As 5 premissas e as 3 dúvidas levantadas na geração dos documentos técnicos e das features foram respondidas pelo operador (`meetings/2026-12-19-09.md`) e aplicadas pela CR-005 (`ARCHITECTURE.md` §9.1, itens 29 a 36): prazo de 72 h do adendo que recomeça (RN-043, RN-059), item da OS com orçamento ou adendo de origem (RN-020), `ENTROU_EM` da fila recriada (RN-013), reenvio do WhatsApp em 3 vezes após 1, 5 e 15 minutos (RN-028), orçamento cancelado sem evento para a OS (RN-018), Cancelada entregue sem liberação (RN-003), uma requisição pendente por estoque mínimo (RN-038) e índice por referência do item da OS (RN-031, decisão técnica). Nenhuma delas consta mais como premissa ou ponto em aberto.

As 6 dúvidas da CR-003 foram respondidas pelo operador e aplicadas pela CR-004 (`ARCHITECTURE.md` §9.1, itens 23 a 28): efeito da recusa de reserva sobre o orçamento e sobre o adendo (RN-043); reconciliação do Execution; falha de envio do WhatsApp (RN-028); formato do telefone (RN-061); almoxarife e o status da OS (RN-046); mecanismo de `entregaLiberada` (RN-059). `ARCHITECTURE.md` §9.3 está vazia.

Nomes **propostos** (não decididos pelo operador): `CobrancaFalhou` (RN-014), `ReservaPecasSolicitada` (RN-011), `ReservaPecasRecusada` (RN-043), `entregaLiberada` (RN-059; mecanismo decidido, nome proposto), `ERR-017` (RN-061; ajustado pela CR-004), `RefazerOrcamentoSolicitado`, status `CANCELADO` e `SUBSTITUIDO_POR_UUID` do orçamento (RN-043, CR-004), `avisos_whatsapp` do Billing (RN-028, CR-004), `outbox_events` do Supplies (RN-043), `supplies-os-events.fifo` (RN-036), `GET /internal/os/nao-encerradas` (RN-031), rota de adendos (RN-020), `os_itens.ORCAMENTO_ORIGEM_UUID` (RN-020, CR-005), `requisicoes_compra.PECA_UUID` e `ux_requisicoes_minimo_pendente` (RN-038, CR-005), `ERR-069` (RN-038, CR-005), rotas `POST /auth/token/equipe` e `POST /auth/token/servico` e seus campos (`usuario`, `senha`, `identificador`, `segredo`; RN-063, CR-007), tabela `usuarios_equipe` (RN-063, CR-007), coluna `clientes.PERFIS` (RN-062, ADR-020) e telefone do seed `11999990001` (RN-061, CR-007).

---

## 4. Approved vs Implemented CRs

| CR | Affected RN | Approved on | Reflected in downstreams |
|---|---|---|---|
| CR-001 | RN-014 (conciliar com RN-049) | 19/12/2026 | ✅ API_CONTRACTS (`CobrancaFalhou`, §6.3), ✅ ARCHITECTURE (compensação, §5.2 e §5.3), ✅ DATA_MODEL (outbox do Billing e histórico da OS), ✅ ACCEPTANCE_CRITERIA (RN-014) |
| CR-002 | RN-011, RN-013, RN-014, RN-020, RN-022, RN-024, RN-028, RN-034, RN-044, RN-046, RN-059 | 19/12/2026 | ✅ DATA_MODEL (§2.1.1, §2.2, §2.3, §2.4, §2.5), ✅ API_CONTRACTS (§1 a §7, §6.6), ✅ ERROR_CATALOG (ERR-016, ERR-068, ajustes), ✅ ARCHITECTURE (§4, §5, §9.1), ✅ SECURITY (§1, §2), ✅ ACCEPTANCE_CRITERIA (blocos das 11 RNs), ✅ glossários |
| CR-003 | RN-028, RN-030, RN-034, RN-041, RN-043, RN-044, RN-046, RN-058, RN-059 (e RN-061, de `meetings/2026-12-19-07.md`) | 19/12/2026 | ✅ DATA_MODEL (§2.1.1, §2.2.1, §2.3.1, §2.3.2, §2.4.3, §2.4.4, §2.4.6), ✅ API_CONTRACTS (§1.5, §1.14, §4, §5.8, §6.2 a §6.6, §7, §8), ✅ ERROR_CATALOG (ERR-007, 008, 009 e 016 retirados; ERR-017 novo; ajustes em ERR-033, 050, 053, 071, 074), ✅ ARCHITECTURE (diagrama, §4, §5, §7, §8, §9.1 a §9.3), ✅ SECURITY (§1, §2, §3, §4), ✅ ACCEPTANCE_CRITERIA (blocos das RNs e RN-061), ✅ glossários |
| CR-004 | RN-028, RN-043, RN-046, RN-059, RN-061 | 19/12/2026 | ✅ DATA_MODEL (§1.2, §2.1.1, §2.2.1, §2.2.3, §2.2.4, §2.2.6, §2.2.7, §2.3.1, §2.3.3, §2.5.1), ✅ API_CONTRACTS (§1.5, §1.14, §2.3, §2, §4.1, §4.2, §6.2 a §6.6, §7, §8), ✅ ERROR_CATALOG (ERR-017 ajustado; notas em ERR-033 e ERR-056), ✅ ARCHITECTURE (§4, §5.1, §5.2, §5.5, §7, §8, §9.1 itens 23 a 28, §9.2, §9.3 vazia), ✅ SECURITY (§2.2, §3, §4, §5), ✅ ACCEPTANCE_CRITERIA (blocos RN-028, 043, 046, 059, 061), ✅ glossários |
| CR-005 | RN-003, RN-013, RN-018, RN-020, RN-028, RN-038, RN-043 (e RN-059, RN-031 como decisão técnica, sem RN nova) | 19/12/2026 | ✅ DATA_MODEL (§1.2, §1.1, §2.1.1, §2.1.2, §2.2.1, §2.2.7, §2.4.1, §2.4.3, §2.5.1, §4), ✅ API_CONTRACTS (§1.14, §1.15, §2.5, §5.3, §5.5, §6.2, §6.3, §6.6, §8, §9), ✅ ERROR_CATALOG (ERR-053 ajustado; ERR-069 proposto), ✅ ARCHITECTURE (§5.1, §5.2, §5.5, §5.6, §7, §8, §9, §9.1 itens 29 a 36, §11), ✅ ACCEPTANCE_CRITERIA (blocos RN-003, 013, 018, 020, 028, 031, 038, 043, 059), ✅ glossários, ✅ `analysis/` e `delivery/fase-4/` das RNs 003, 013, 018, 020, 028, 031, 038, 043 e 059 |
| CR-007 | RN-013, RN-028, RN-050, RN-052, RN-053, RN-062, RN-063 (PEND-009 a PEND-014; sem mudança de RN em RN-010, RN-011 e RN-037) | 19/12/2026 | ✅ DATA_MODEL (§1.3, §2.3.1, §2.3.3, §2.3.4, §2.3.5, §2.5.1, §3, §4), ✅ API_CONTRACTS (§3.7, §5.1, §6.6, §7, §9, §10.1, §10.2), ✅ ERROR_CATALOG (ERR-014, ERR-070, ERR-073 ajustados; nota da função de login), ✅ ARCHITECTURE (§1, §2, §3, §4, §5.1, §6, §6.1, §6.2, §7, §8, §9, §9.1 itens 43 a 50, §9.2, §9.3, §11), ✅ SECURITY (§1, §1.1 a §1.3, §2.2, §3, §6, §7), ✅ ACCEPTANCE_CRITERIA (blocos RN-013, 028, 037, 050, 052, 053, 061, 062, 063), ✅ TEST_STRATEGY (L-03, L-04, L-06, L-07, L-11 resolvidas ou reduzidas; L-12 nova; §1.2, §1.3, §4, §6), ✅ glossários, ✅ `analysis/` e `delivery/fase-4/` das RNs 010, 011, 013, 028, 037, 046, 050, 051, 052, 053, 056, 061, 062 e 063 |
| CR-006 | RN-046, RN-056 (RN-062 e RN-063 novas; RN-050 e RN-051 pela resposta 7) | 19/12/2026 | ✅ DATA_MODEL (§1, §2.3.4; sem tabela nova), ✅ API_CONTRACTS (§7, §8, §10), ✅ ARCHITECTURE (§1, §6, §6.1, §7, §8, §9.1 itens 37 a 42, §9.2 itens 9 a 12), ✅ SECURITY (§1, §1.1 a §1.3, §3, §5, §6), ✅ ACCEPTANCE_CRITERIA (blocos RN-046, 056, 062, 063), ✅ glossários, ✅ `analysis/` e `delivery/fase-4/` das RNs 046, 056, 062 e 063 |
| CR-008 | RN-028, RN-050, RN-052, RN-056, RN-062, RN-063 e a nova RN-064 (ADR-021) | 19/12/2026 | ✅ DATA_MODEL (§1.3, §1.6, §2.2.8, §2.3.1, §2.3.4, §2.3.5, §2.6, §3, §4), ✅ API_CONTRACTS (§4.11, §7, §9, §10.1, §10.2, §10.4), ✅ ERROR_CATALOG (ERR-018, ERR-079, ERR-080 e ERR-081 propostos), ✅ ARCHITECTURE (§1, §2, §3, §4, §6, §6.1, §6.2, §7, §8, §9, §9.1 itens 51 a 57, §9.2 itens 12 a 19, §11), ✅ SECURITY (§1, §1.1 a §1.4, §3, §5, §6, §7), ✅ ACCEPTANCE_CRITERIA (blocos RN-028, 050, 052, 056, 062, 063 e RN-064), ✅ TEST_STRATEGY (L-04 resolvida; RN-064), ✅ glossários, ✅ `analysis/` e `delivery/fase-4/` das RNs 028, 050, 052, 056, 062, 063 e 064 |
| CR-009 | RN-050 (ADR-022, ADR-023) | 20/12/2026 | ✅ ARCHITECTURE (§7, §9.1 itens 58 a 60), ✅ SECURITY (§6, endpoint do EKS aberto como risco aceito), ✅ TRACEABILITY, ✅ analysis/ e feature da RN-050 (tasks 13 a 17: descoberta por tags e nomes, sem SSM) |
| CR-010 | RN-004, RN-016 | 20/12/2026 | ✅ ACCEPTANCE_CRITERIA (cenários do pagamento manual e do orçamento manual); código do Billing |

## 5. Decisões (ADR) refletidas

| ADR | Destino |
|---|---|
| ADR-004 | `ERROR_CATALOG.md`, `API_CONTRACTS.md` (códigos HTTP) |
| ADR-006 | N/A de UI_SPEC (`ARCHITECTURE.md` §10) |
| ADR-009 | `DATA_MODEL.md` §2.5, `ARCHITECTURE.md` §1 |
| ADR-010 | `ARCHITECTURE.md` §3, §5.2 |
| ADR-011 | `ARCHITECTURE.md` §6, `SECURITY.md` §5 |
| ADR-012 | `DATA_MODEL.md` §2.3.1, `SECURITY.md` §1 e §3; **exceção estendida a `usuarios_equipe` pela CR-008** (`DATA_MODEL.md` §2.3.5, `SECURITY.md` §1.2, `ARCHITECTURE.md` §9.1 item 52) |
| ADR-013 | `DATA_MODEL.md` §3 (fora do escopo) |
| ADR-014 | `DATA_MODEL.md` §2.4.1, `ACCEPTANCE_CRITERIA.md` (RN-038) |
| ADR-015 | **Substituída pela ADR-016**; os documentos agora citam a ADR-016 |
| ADR-017 | **Substitui a ADR-001**: `SECURITY.md` §1, `API_CONTRACTS.md` §10, `ARCHITECTURE.md` §8 e §9.1, `ACCEPTANCE_CRITERIA.md` (RN-046, RN-062) |
| ADR-018 | **Amplia a ADR-012** (ajustada pela ADR-020 quanto ao perfil fixo): `DATA_MODEL.md` §2.3.4, `SECURITY.md` §1 e §3, `ACCEPTANCE_CRITERIA.md` (RN-062) |
| ADR-019 | **Cada serviço provisiona a sua infraestrutura; shared-infra e repositórios arquivados só de referência** (ajustada pela ADR-021 quanto a rede e cluster): `ARCHITECTURE.md` §1, §6, §7, §8 e §9.1 (itens 41 e 44), `SECURITY.md` §6, `ACCEPTANCE_CRITERIA.md` (RN-050), `quality/TEST_STRATEGY.md` §4 |
| ADR-021 | **Rede e cluster compartilhados, criados pelo repositório da OS; os outros 4 serviços fazem deploy nele** (ajusta a ADR-019): `ARCHITECTURE.md` §1, §6, §7, §8 e §9.1 (item 56) e §9.2 (item 19), `SECURITY.md` §6, `ACCEPTANCE_CRITERIA.md` (RN-050), `delivery/fase-4/RN-050`, `delivery/HANDOVER_LOG.md` |
| ADR-022 | **Endpoint público do EKS aberto, risco aceito**: `SECURITY.md` §6, `ARCHITECTURE.md` §7 e §9.1 (item 60) |
| ADR-023 | **Um único ambiente na AWS**: `ARCHITECTURE.md` §7 e §9.1 (item 59), feature RN-050 |
| ADR-020 | **O login lê e usa os perfis do cadastro do cliente** (ajusta a ADR-018; **ajustada pela RN-062 da CR-008**: o perfil do cliente é só `cliente`, valor único e não editável): `DATA_MODEL.md` §2.3.1 e §2.3.4, `SECURITY.md` §1.1, §1.3 e §6, `API_CONTRACTS.md` §10.1, `ARCHITECTURE.md` §9.1 (itens 45 e 51) e §9.2 (item 12, resolvido), `ACCEPTANCE_CRITERIA.md` (RN-062) |
| ADR-016 | `DATA_MODEL.md` §2.3.1, §2.3.2, §2.4.4, `API_CONTRACTS.md` §4 e §5.8, `ERROR_CATALOG.md` (retirada de ERR-007, 008, 009, 016), `SECURITY.md` §1, `ACCEPTANCE_CRITERIA.md` (RN-030, 034, 041, 046, 058), `ARCHITECTURE.md` §8 e §9.1 |
