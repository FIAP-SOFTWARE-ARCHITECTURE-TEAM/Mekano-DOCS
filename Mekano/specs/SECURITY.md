# Security — Mekano

> **Derived from:** REQUIREMENTS.md §2 (atores e permissões), RN-006, RN-015, RN-027, RN-034, RN-037, RN-039, RN-046, RN-047, RN-028, RN-056, RN-060, RN-061, RN-062, RN-063, RN-064; CR-002, CR-003, CR-004, CR-006, CR-007, CR-008; DECISIONS.md (ADR-003, ADR-007, ADR-012, ADR-016, ADR-017, ADR-018, ADR-019, ADR-020, ADR-021; a ADR-001 foi substituída pela ADR-017 e a ADR-015 pela ADR-016; a ADR-018 é ajustada pela ADR-020); `reverse/<BC>/REVERSE_REPORT_*` §5 e `reverse/DIVERGENCIAS_CONSOLIDADO.md` (D-26, C-12, D-60 a D-67); `quality/SECURITY_AUDIT_2026-12-17-2028.md`.
> **Last updated:** 20/12/2026 (CR-008)

Estado atual (HEAD congelado): **nenhum endpoint dos 5 microsserviços exige autenticação**; todas as anotações de perfil estão comentadas e não existe emissor de token de serviço (D-26, C-12). Este documento define o **alvo** exigido pela RN-046. Os dados são fictícios (ADR-007), de modo que a proteção de acesso por perfil é o controle principal.

## 1. Authentication

**Emissão e validação (RN-046, RN-062, RN-063; ADR-017, CR-006):** **todos os tokens (cliente, equipe e serviço) são emitidos pela função de login do Mekano-Serverless**, que **está no escopo** do produto (repositório canônico; a cópia em `mekano-shared-infra/lambdas/auth` é espelho); **os 5 serviços apenas validam**. O legado `Mekano-API` deixa de ser o emissor de referência. Só a **pessoa física** faz login, por CPF: o produto não tem cliente pessoa jurídica (ADR-016, que substitui a ADR-015). A função lê **UUID, CPF, nome, status e perfil** do cadastro de clientes do Registry (ADR-012, ampliada pela ADR-018). **O perfil do cliente no token é só `cliente`, valor único e não editável** (RN-062, CR-008; o ponto dos perfis da ADR-020 fica ajustado: a coluna do Registry só admite `cliente` e não há API de alteração), e a correção de documento é **só de CPF**. A **equipe** entra com **usuário e senha cadastrados no Registry** (o **administrador** cadastra a equipe e o **primeiro administrador nasce do seed**, ADR-003) e os **serviços** com **identificador e segredo guardados no Secrets Manager** (RN-063, CR-007, CR-008; §1.2). **Limite de tentativas** (RN-064, CR-008): 5 tentativas erradas por CPF ou usuário, ou por origem, bloqueiam novas tentativas por 15 minutos (§1.4).

| Método | Provedor | Escopo |
|---|---|---|
| JWT de equipe (EdDSA) | Função de login do Mekano-Serverless (RN-063), com a mesma chave e o mesmo emissor do token de cliente; os serviços validam com a chave pública. **A equipe se autentica com usuário e senha cadastrados no Registry** (senha só como hash; CR-007, PEND-009) | Recepcionista, Mecânico, Almoxarife, Administrador, em todos os 5 serviços (RN-046) |
| JWT do cliente por CPF | Função de login do Mekano-Serverless (RN-062, ADR-017) | Perfil `cliente` (valor em `groups`; pessoa física): aprovar ou reprovar orçamento, pagar, acompanhar a própria OS (inclusive `GET /os/{id}/status`, que agora exige login). Contrato do token em §1.1 |
| Token de serviço | Mesma função (RN-063); os serviços validam com a chave pública. **Cada serviço se autentica com um identificador e um segredo guardados no Secrets Manager** (CR-007, PEND-009) | Chamadas entre serviços (RN-046): `service:execution`, `service:registry`, `service:billing`, `service:os`, `service:supplies-purchase`, `service:estoque` (os dois últimos já aparecem comentados no código) |
| Assinatura HMAC-SHA256 (`x-signature`) | Mercado Pago | Único endpoint sem JWT: `POST /api/v4/mercado-pago/webhooks`. Assinatura ausente ou inválida é recusada com 401 (RN-027); hoje a verificação é opcional |
| Credencial de banco somente leitura | Postgres do Registry | Função de login, `SELECT` **só em UUID, CPF, nome, status e perfil** do cadastro de clientes (ADR-012, ADR-018) e, para o login da equipe, **só nas colunas de login da tabela de usuários da equipe** (`DATA_MODEL.md` §2.3.5). **A exceção da ADR-012 se estende a essa tabela, com a mesma credencial somente leitura (decidido na CR-008, RN-063).** Sem acesso a `TELEFONE`, `EMAIL` nem às demais colunas. Sem `INSERT`, `UPDATE`, `DELETE` nem acesso a outras tabelas (o contador de tentativas fica em tabela própria da função, não no Registry: §1.4). **Hoje:** a credencial vem de GitHub Secrets e é gravada em texto na configuração da Lambda, sem prova de usuário somente leitura (§1.3) |

Validação do JWT em cada serviço (chave pública compartilhada: no alvo, a guardada em Secrets Manager e provisionada pelo repositório do emissor, o Mekano-Serverless, já que o `mekano-shared-infra` é só referência, ADR-019; no monólito, Secret K8s), sem autenticação "proativa" implícita; `/q/health/**` fica aberto às sondas do Kubernetes. **Exceção (21/12/2026):** `/q/metrics` também fica aberto dentro do cluster, porque o coletor do Prometheus não envia token; ele não é exposto fora do cluster. `/q/openapi` e o Swagger ficam só em dev e teste.

### 1.1 Contrato do token JWT (RN-062, RN-063; ADR-017)

Os claims são os que o **código do Mekano-Serverless já emite** (`reverse/Serverless/`, CAND-SLS-006 a CAND-SLS-009); os serviços passam a exigir estes, e **não** o perfil `CLIENTE` nem o claim `clienteUuid`, que os documentos anteriores esperavam.

| Item | Valor |
|---|---|
| Assinatura | Ed25519 (`alg` = `EdDSA`, `typ` = `JWT`, `kid` padrão `mekano-ed25519-01`); chave privada em PEM PKCS8 lida do **Secrets Manager** (`mekano/<env>/auth/jwt-private-key`, cache de 300 s) pela função, e não mais por variável de ambiente |
| `iss` e `aud` | `mekano-api` nos dois |
| `sub` | UUID do cliente |
| `name` | Nome do cliente (dado pessoal no token, que viaja em cabeçalho; ADR-018) |
| `groups` | **Sempre `["cliente"]`** para o token de cliente (RN-062, CR-008): o perfil do cliente é só `cliente`, valor único e **não editável**. A função lê a coluna de perfil do cadastro (nome proposto `PERFIS`, com CHECK de valor único e sem API de alteração, `DATA_MODEL.md` §2.3.4) e a usa em `groups`; não há perfil `CLIENTE` nem claim de perfil à parte |
| `jti` | Identificador aleatório de cada token |
| `iat`, `nbf`, `exp` | Instantes de emissão, início e expiração |
| Validade | 900 s (15 min; configurável por `JWT_TTL_SECONDS`); sem refresh token |
| Ausentes | `clienteUuid`, `cpf` e `role` |

Resposta de sucesso: `200 {access_token, token_type: "Bearer", expires_in}`. A mesma resposta uniforme `401 AUTHENTICATION_FAILED` vale para CPF inexistente e cliente inativo, sem revelar qual ocorreu (RN-062). Respostas com `cache-control: no-store`; CPF, token e chave nunca vão para log. Contrato HTTP em `API_CONTRACTS.md` §10.

Regra de aplicação do token de cliente: o serviço compara o **`sub`** (UUID do cliente) com o cliente dono do recurso; o claim `clienteUuid` não existe.

### 1.2 Tokens de equipe e de serviço (RN-063)

A função de login emite também os tokens de **equipe** (mecânico, recepção, almoxarife e administrador) e os de **serviço** entre os serviços, com **a mesma chave e o mesmo emissor** (`iss` = `mekano-api`) dos tokens de cliente. No código atual a função **não** os emite (a porta de tokens só gera token de cliente; CAND-SLS-013). **Decidido na CR-007 (PEND-009, RN-063):**

| Quem | Como prova quem é | Onde fica a credencial |
|---|---|---|
| Equipe (mecânico, recepção, almoxarife, administrador) | **Usuário e senha** (campos propostos: `usuario`, `senha`) | Cadastro de usuários da equipe no **Registry** (tabela proposta `usuarios_equipe`, `DATA_MODEL.md` §2.3.5); a senha é guardada **só como hash** (nunca em claro nem reversível) |
| Serviço (`service:execution`, `service:registry`, `service:billing`, `service:os`, `service:supplies-purchase`, `service:estoque`) | **Identificador e segredo** (campos propostos: `identificador`, `segredo`) | **Secrets Manager** (nome do segredo proposto, um por serviço); lido pela função de login por permissão IAM mínima |

Claims **propostos** (a decisão do operador não os fixa): equipe com `sub` = UUID do usuário, `name` = nome e `groups` = `[<perfil>]` (`recepcionista`, `mecanico`, `almoxarife` ou `administrador`, conforme §2.1); serviço com `sub` = identificador do serviço e `groups` = `["service:<nome>"]`. Validade e demais claims como os do cliente (§1.1); o administrador herda os perfis na validação dos serviços (§2.1), sem receber vários perfis no token. Rotas e formato em `API_CONTRACTS.md` §10.2.

Cuidados: resposta uniforme `401 AUTHENTICATION_FAILED` para usuário inexistente, inativo ou senha errada, e para identificador ou segredo inválidos, sem dizer qual falhou; comparação do segredo em tempo constante; usuário, senha, segredo e token **nunca** vão para log; `cache-control: no-store`. O login da equipe e o dos serviços **seguem o limite de tentativas do login do cliente** (RN-064, §1.4). **Cadastro (CR-008, RN-063):** os usuários da equipe são **cadastrados pelo administrador** no Registry (`POST /usuarios-equipe`, proposto; só o perfil `administrador`; `API_CONTRACTS.md` §4.11) e o **primeiro administrador nasce do seed** do Registry (ADR-003: senha de demonstração conhecida, risco aceito por serem dados fictícios; o seed grava só o hash). A **função de login lê a tabela `usuarios_equipe` com a mesma credencial somente leitura** do cliente: a exceção da ADR-012 fica estendida a essa tabela como **decisão da CR-008**. Troca e recuperação de senha não foram decididas.

### 1.3 Divergências do código do login (D-60 a D-64)

| Tema | Código atual (`Mekano-Serverless @ e1d22b8`) | Alvo |
|---|---|---|
| Banco lido | Procura o RDS `mekano-<env>` do monólito | Banco do Registry (ADR-012) |
| Fonte dos dados | View `auth_customer_view`, criada só pelo monólito (migration V40); nenhum microsserviço a cria | Leitura do cadastro de clientes do Registry (colunas em `DATA_MODEL.md` §2.3.4) e, para a equipe, da tabela de usuários da equipe (§2.3.5); quem cria a visão ou a leitura direta: pendente (task no Registry, feature RN-062) |
| Colunas lidas | `display_name`, `status` e `roles` (além de UUID e CPF) | UUID, CPF, nome, status e **perfil** (ADR-018; RN-062, CR-008): o perfil é só `cliente`, valor único e não editável; a coluna do Registry (nome proposto `PERFIS`) tem CHECK de valor único e a função continua a ler e a usar em `groups` |
| Credencial do banco | `DB_USERNAME` e `DB_PASSWORD` de GitHub Secrets, gravados em texto na configuração da Lambda; sem Secrets Manager; sem prova de usuário somente leitura | Credencial somente leitura (ADR-012); onde guardá-la: não decidido |
| Chave privada do JWT | `JWT_PRIVATE_KEY_B64` de GitHub Secret, em variável de ambiente | Não decidido (os segredos de serviço, esses sim, vão para o Secrets Manager, §1.2) |
| Conexão | JDBC sem pool e sem TLS explícito na URL | A definir |
| Tentativas | Sem limite nem proteção contra enumeração por tempo; só o gateway poderia limitar | **Limite de 5 tentativas erradas e bloqueio de 15 minutos, por CPF ou usuário e por origem** (RN-064, CR-008; §1.4) |
| Rota pública | `POST /auth/token` (README e gateway K8s) × `POST /api/auth/token` (gateway do `mekano-shared-infra`) | **`POST /auth/token`** (decidido, ADR-020, CR-007); o gateway do `mekano-shared-infra` é só referência |
| Validação nos serviços | Nenhum dos 5 serviços valida token; o authorizer previsto no gateway não existe | RN-046 |

### 1.4 Limite de tentativas de login (RN-064, CR-008)

A função de login bloqueia por **15 minutos** novas tentativas depois de **5 tentativas erradas** para o mesmo **CPF ou usuário**, ou a partir da mesma **origem**. Controles (propostos, a confirmar; contrato em `API_CONTRACTS.md` §10.4, armazenamento em `DATA_MODEL.md` §2.6):

- **Contadores independentes** por CPF ou usuário e por origem; qualquer um que chegue a 5 bloqueia. O login de serviço conta só por origem.
- **Conta o `401` também para CPF ou usuário inexistentes**, para o contador não revelar o que existe (proteção contra enumeração); durante o bloqueio a função recusa **sem consultar o Registry** e mesmo com a credencial correta, o que também impede ataque de força bruta por tempo de resposta.
- **Resposta:** `429` com `Retry-After` (ERR-079, proposto) ou, como alternativa, o mesmo `401 AUTHENTICATION_FAILED`.
- **Dados do contador:** CPF e usuário **só como HMAC** (segredo no Secrets Manager); a origem também como hash; item com TTL; sem CPF, usuário ou senha em log.
- **Limites do controle:** o bloqueio por origem pode atingir vários usuários atrás do mesmo NAT, e o bloqueio por CPF permite que um terceiro **bloqueie o login de um cliente** (negação de acesso por 15 minutos) digitando o CPF dele errado; ambos são consequência da regra como escrita (§6).

## 2. Authorization

### 2.1 Perfis e mapeamento com o código

| Perfil (REQUIREMENTS §2) | Papel no JWT (alvo) | Papel no código legado | Permissões declaradas | RN |
|---|---|---|---|---|
| Recepcionista | `recepcionista` | `atendente` | Abrir OS; cadastrar cliente e veículo; cancelar OS antes de Finalizada; entregar o veículo; **opera o pagamento manual** (confirmar, cancelar e sincronizar pedidos) | RN-001, RN-002, RN-005, RN-046 |
| Mecânico | `mecanico` | `mecanico` | Executar serviços; cancelar OS antes de Finalizada; **pedir adendo de orçamento**. Não finaliza a OS (a Execução finaliza) | RN-001, RN-007, RN-020 |
| Almoxarife | `almoxarife` | inexistente | Gerencia peças, estoque, baixas manuais e requisições de compra | RN-037, RN-039 |
| Administrador | `administrador` | `admin` | **Herda os perfis de mecânico, recepção e almoxarife** (RN-046); corrige o CPF do cliente; **aprova requisição de compra**. **Não dá baixa manual de estoque** (RN-037, exclusiva do almoxarife) | RN-034, RN-037, RN-046, RN-060 |
| Cliente | `cliente` (valor em `groups`, §1.1) | `cliente` | Aprova ou reprova orçamento, paga, acompanha a OS; **não cancela a OS**. Só pessoa física, identificada por CPF (ADR-016); consulta só a própria OS | RN-001 |
| Sistema | `service:*` | inexistente | Gera orçamento, expira orçamento, baixa estoque, abre solicitação de compra, emite eventos | RN-016, RN-017, RN-036, RN-038 |

**O perfil `financeiro` do código deixa de existir** (RN-046, CR-002): não há mais perfil financeiro e a recepção opera o pagamento manual. Onde a RN diz "somente" (RN-037, RN-060), o endereçamento exclusivo prevalece sobre a herança do administrador.

### 2.2 Matriz de perfis por endpoint (RN-046, RN-060)

Legenda: **X** permitido por RN explícita; **H** permitido ao administrador **por herança** (RN-046: herda mecânico, recepção e almoxarife); **x** permitido por **proposta** derivada do legado ou do código (aguarda confirmação do operador); **-** negado. Colunas: REC recepcionista, MEC mecânico, ALM almoxarife, ADM administrador, CLI cliente, SVC token de serviço. Onde há **X** com a palavra "somente", os demais perfis são negados. **Todo endpoint exige token**, inclusive `GET /os/{id}/status`.

#### OS-Service

| Endpoint | RN | REC | MEC | ALM | ADM | CLI | SVC |
|---|---|---|---|---|---|---|---|
| `POST /os` | RN-005 | X | - | - | H | - | - |
| `GET /os`, `GET /os/filtro` | RN-013 | x | x | - | H | - | - |
| `GET /os/tempo-medio` | RN-057 | x | - | - | H | - | - |
| `GET /os/{id}`, `GET /os/{id}/detalhamento` | RN-012 | x | x | - | H | X (só a própria OS) | - |
| `GET /os/{id}/status` (**agora autenticado**) | RN-046 | X (qualquer OS) | X (qualquer OS) | **X (qualquer OS)** | H (qualquer OS) | X (**só a própria OS**; 403 se de outro cliente) | X (Execution) |
| `PUT /os/{id}` | — | x | - | - | H | - | - |
| `PUT /os/{id}/iniciar-diagnostico`, `finalizar-diagnostico`, `iniciar-execucao` | RN-016 | - | X | - | H | - | X (Execution) |
| `PUT /os/{id}/cancelar` | RN-001 | X | X | - | H | **- (RN-001)** | - |
| `PATCH /os/{id}/entregar` | RN-003 | X | - | - | H | - | - |
| `GET /internal/os/nao-encerradas` (rota proposta) | RN-031 | - | - | - | - | - | X (Registry) |
| `PUT /os/{id}/finalizar-execucao` | RN-007 | **removido** | | | | | |

#### Billing-Service

| Endpoint | RN | REC | MEC | ALM | ADM | CLI | SVC |
|---|---|---|---|---|---|---|---|
| `POST /orcamentos` | RN-016 | x | - | - | H | - | X |
| `GET /orcamentos/{uuid}` | — | x | x | - | H | X (o próprio) | - |
| `POST /orcamentos/{uuid}/aprovar`, `/reprovar` | RN-019 | - | - | - | - | X | - |
| `POST /orcamentos/{uuid}/adendos` (rota proposta) | RN-020 | - | **X** | - | H | - | - |
| `POST /mercado-pago/pedidos`, `.../qrcode.png`, `.../tentar-novamente` | RN-022, RN-025 | x | - | - | H | X | - |
| `GET /pagamentos/{uuid}`, `GET /mercado-pago/pedidos[/{uuid}]` | RN-024 | x | - | - | H | X (o próprio) | - |
| `POST /pagamentos`, `POST /pagamentos/{uuid}/confirmar` (pagamento manual) | RN-022, RN-046 | **X** | - | - | H | - | - |
| `POST /mercado-pago/pedidos/{uuid}/sincronizar`, `/cancelar` | RN-025, RN-046 | **X** | - | - | H | - | - |
| `POST /mercado-pago/pedidos/{uuid}/simular-pagamento` | RN-015 | - | - | - | x (só dev/teste) | - | - |
| `GET /mercado-pago/pos`, `/lojas`, `/configuracao` | — | - | - | - | x | - | - |
| `POST /mercado-pago/webhooks` | RN-027 | assinatura HMAC, sem JWT | | | | | |

Sem o perfil `financeiro`, a recepção ficou com o pagamento manual (resposta 13); `sincronizar` e `cancelar` entram nessa mesma operação por interpretação da resposta.

#### Execution-Service

| Endpoint | RN | REC | MEC | ALM | ADM | CLI | SVC |
|---|---|---|---|---|---|---|---|
| `GET /execucoes`, `/execucoes/{osUuid}`, `/historico`, `/status` | RN-013 | x | X | - | H | - | - |
| `POST /execucoes/{osUuid}/iniciar-diagnostico`, `/finalizar-diagnostico`, `/iniciar-reparo` | RN-016 | - | X | - | H | - | - |
| `POST /execucoes/{osUuid}/pausar`, `/retomar` | RN-057 | - | X | - | H | - | - |
| `POST /execucoes/{osUuid}/finalizar`, `/reprocessar-finalizacao` | RN-007, RN-008 | - | X | - | H | - | - |
| `POST /execucoes/{osUuid}/simular-aprovacao` | RN-015 | - | - | - | x (só dev/teste) | - | - |
| `GET /fila`, `/fila/{osUuid}` | RN-013 | x | X | - | H | - | - |
| `POST /fila`, `PATCH /fila/{osUuid}/prioridade`, `/mecanico` | RN-013 | x | - | - | H | - | x (OS) |

#### Registry-Service

| Endpoint | RN | REC | MEC | ALM | ADM | CLI | SVC |
|---|---|---|---|---|---|---|---|
| `POST/PUT /clientes`, `POST/PUT /veiculos` | RN-005, RN-030 | X | - | - | H | - | - |
| `GET /clientes`, `/veiculos` (lista e por uuid) | RN-033 | x | - | - | H | - | X (OS, Billing) |
| `DELETE /clientes/{uuid}`, `/veiculos/{uuid}`; `PATCH .../reativar` | RN-031, RN-032 | - | - | - | x | - | - |
| `PATCH /clientes/{uuid}/documento` (só CPF) | RN-034 | - | - | - | **X (somente administrador)** | - | - |
| `POST/PUT/DELETE /pecas`; `PATCH /pecas/{uuid}/reativar` | RN-039 | - | - | X | H | - | - |
| `GET /pecas` (lista e por uuid) | RN-043 | x | x | X | H | - | X (OS) |
| `POST/PUT/DELETE /servicos`; `PATCH .../reativar` | RN-021 | - | - | - | x | - | - |
| `GET /servicos` (lista e por uuid) | — | x | x | - | H | - | X (OS) |
| `POST /internal/pecas/batch` | RN-043 | - | - | - | - | - | X (Supplies) |

#### Supplies-Service

| Endpoint | RN | REC | MEC | ALM | ADM | CLI | SVC |
|---|---|---|---|---|---|---|---|
| `POST /internal/estoque/movimentos` (**mantido para uso operacional do almoxarife**, PEND-014a, CR-007) | RN-037, RN-010, RN-036 | - | - | **X (somente almoxarife)** | **- (RN-037 prevalece; sem herança)** | - | - (sem chamador entre serviços; a OS não o chama mais) |
| `GET /internal/estoque/{pecaUuid}`, `/abaixo-minimo` | RN-038 | - | - | X | H | - | X |
| `PUT /estoque/{pecaUuid}/minimo` | RN-038, RN-039 | - | - | X | H | - | - |
| `POST /estoque/{pecaUuid}/baixas` | RN-037 | - | - | **X (somente almoxarife)** | - | - | - |
| `POST /requisicoes-compra`, `/enviar`, `/cancelar`, `/receber` | RN-044, RN-039 | - | - | X | H | - | X (abertura automática) |
| `GET /requisicoes-compra[/{uuid}]` | RN-039 | - | - | X | H | - | - |
| `POST /requisicoes-compra/{uuid}/aprovar` | RN-060 | - | - | **-** | **X (somente administrador)** | - | - |
| `POST /nf-entrada`, `/nf-entrada/{uuid}/cancelar`, `GET /nf-entrada[/{uuid}]` | RN-040 a RN-042 | - | - | X | H | - | - |

A equipe (recepção, mecânico, **almoxarife** e administrador) consulta o status de **qualquer OS** (RN-046, CR-003; o almoxarife foi confirmado como permitido pela CR-004, `ARCHITECTURE.md` §9.1 item 27); só o cliente fica restrito à própria OS. A baixa manual (`POST /estoque/{pecaUuid}/baixas`) é **só do almoxarife**: o administrador fica com "-" (RN-037).

Regras de aplicação: (a) o token do Cliente só acessa recursos cujo cliente coincida com o **`sub`** do token (UUID do cliente; não existe claim `clienteUuid`, §1.1); (b) perfil `SISTEMA` não faz login, só chamadas entre serviços; (c) `403` com `ERR-071` a `ERR-075` quando o perfil não permite; (d) eventos não passam por perfil e sim por permissões IAM (seção 4); (e) o administrador herda mecânico, recepção e almoxarife, **exceto RN-037 e RN-060** (baixa manual e aprovação de compra, que são exclusivas); (f) o produto só tem pessoa física (ADR-016), e todo token de cliente é de pessoa física, por CPF.

## 3. Sensitive Data

| Campo | Classificação | Proteção |
|---|---|---|
| `clientes.CPF`, `EMAIL`, `TELEFONE`, `ENDERECO_*`, `NOME` | Identificador pessoal **fictício** (ADR-007). **O telefone** é obrigatório, com 10 ou 11 dígitos, DDD e sem DDI (RN-061, CR-004), é consultado pelo Billing no Registry com token de serviço e **não é guardado** no Billing (nem em `avisos_whatsapp`, nem em logs ou em `ULTIMO_ERRO`; o DDI `55` é acrescentado só na chamada à Evolution API) | Hoje devolvidos em claro e sem autenticação (achado de baixo risco aceito). Alvo: só perfis da matriz; sem mascaramento obrigatório; RDS criptografado, privado |
| `os.RECEBIDO_POR` | Nome de quem retirou o veículo | Trafega em `OSEntregue` e nas observações; sem mascaramento (aceito) |
| `orcamentos`, `pagamentos`, `pedidos_pagamento` (`QR_DATA`, `ERRO_MENSAGEM`, `MERCADO_PAGO_ORDER_ID`) | Financeiro | Perfis da matriz; `ERRO_MENSAGEM` pode conter detalhe do gateway |
| `MERCADO_PAGO_ACCESS_TOKEN`, segredo do webhook | Segredo | GitHub Secrets e segredo do cluster; nunca no repositório |
| Senha da equipe (tabela de usuários da equipe, Registry) | Segredo | **Só hash** da senha (algoritmo de hash com sal a definir na task; nunca em claro nem reversível); a função de login lê só o necessário ao login; senha nunca em log nem em resposta (CR-007, RN-063; `DATA_MODEL.md` §2.3.5) |
| Identificador e segredo de serviço | Segredo | AWS Secrets Manager (um por serviço, nome proposto), lido pela função de login por IAM mínima; o serviço guarda o seu próprio segredo em segredo do cluster ou do Secrets Manager, nunca no repositório (CR-007, RN-063) |
| Credenciais de banco | Segredo | AWS Secrets Manager, lidas por IRSA restrita ao ServiceAccount. Padrões `mekano/mekano` versionados em `application.properties`, `docker-compose` e `.env.example` devem valer só em dev local e **não** ter fallback em produção (decisão técnica direta) |
| Chave pública do JWT | Configuração (não é segredo) | Chave pública compartilhada: no alvo, em Secrets Manager provisionado pelo repositório do emissor (Mekano-Serverless; o `mekano-shared-infra` é só referência, ADR-019); no monólito, Secret K8s montado |
| Chave privada do JWT (função de login) | Segredo | Hoje em GitHub Secret (`JWT_PRIVATE_KEY_B64`), gravada como variável de ambiente da Lambda; destino não decidido (§1.3) |
| Nome do cliente no token (`name`) | Dado pessoal **fictício** (ADR-007) | Vai no JWT, que viaja em cabeçalho; decidido pela ADR-018 |
| Credencial somente leitura da função de login | Segredo | Usuário de banco dedicado, `SELECT` apenas em UUID, CPF, nome, status e perfil do cadastro de clientes (ADR-012, ADR-018) e nas colunas de login de `usuarios_equipe` (RN-063; exceção estendida na CR-008). Hoje sem prova de ser somente leitura (§1.3) |
| Contador de tentativas de login (`login_tentativas`) | Dado de controle | DynamoDB da função (proposto); CPF e usuário só como HMAC, origem como hash; TTL; segredo do HMAC no Secrets Manager (RN-064, CR-008; `DATA_MODEL.md` §2.6) |
| Senha do Grafana | Segredo | **Em segredo fora do repositório** (Secrets Manager ou Secret K8s); a **senha padrão hoje versionada é considerada exposta e deve ser trocada** (RN-056, CR-008); acesso restrito (§6) |
| Credencial da Evolution API (URL, chave, instância) e número da recepção (Billing) | Segredo; configuração | A credencial vai em segredo (Secrets Manager ou Secret K8s), nunca no repositório; o **número da recepção é configuração do Billing** (RN-061), não segredo, e segue o mesmo formato de 10 ou 11 dígitos. A **Evolution API é implantada pelo repositório do Billing** (instância `mekano`; a **chave em segredo**, nunca no repositório; manifestos reaproveitados de `k8s/evolution*.yaml` do repositório K8s arquivado, com volume persistente da sessão do WhatsApp, que é dado sensível: a sessão pareada dá acesso à conta; CR-007, `ARCHITECTURE.md` §6.2). A falha de envio é registrada em `avisos_whatsapp` (§5), sem o telefone, e a falha definitiva gera alerta (RN-048) |
| `nf_entradas.CHAVE_ACESSO` | Identificador fiscal fictício | Aparece em log de duplicidade; aceitável |

Sem checklist LGPD (ADR-007); `PROJECT_CHARTER.md` mantém `compliance: false`. Se algum dado real passar a ser usado, o ADR-007 deve ser substituído.

## 4. Segurança entre serviços e infraestrutura

- **Chamadas REST entre serviços** com token de serviço; o serviço de destino aceita só o papel correspondente (ex.: `service:supplies-purchase` no lote de peças do Registry).
- **Mensageria:** IRSA com permissão mínima por serviço: OS publica no tópico e consome `os-inbound`; Billing, Execution e **Supplies** têm `sqs:SendMessage` em `os-inbound` (hoje só o Billing o declara, C-09; o Supplies publica `ReservaPecasRecusada`, proposto, CR-003); Supplies recebe também permissão de consumo da sua fila; Registry não usa mensageria.
- **Banco:** RDS privado e criptografado, `storage_encrypted = true`, grupo de segurança restrito aos nós do EKS (hoje, na falta dele, a VPC inteira: ajustar), backup com retenção maior que zero (endurecimento decidido para desenvolvimento direto), DynamoDB com criptografia em repouso e PITR.
- **CORS:** hoje `origins: *` em OS, Execution e Registry; sem front-end (ADR-006) o alvo é restringir ao necessário ou desligar.
- **Swagger UI e OpenAPI:** hoje sempre incluídos, inclusive em produção; mantidos por exigência do trabalho (consumo via Swagger, ADR-006), protegidos pela mesma autenticação quando possível.
- **Contêiner:** usuário não root (já ocorre em Billing e Execution; replicar).
- **Simulações:** `simular-aprovacao` (Execution) e `simular-pagamento` (Billing) só funcionam em desenvolvimento ou teste local; na demonstração e em qualquer outro ambiente ficam desligadas, com 403 (RN-015).
- **Mensagens inválidas:** DLQ direta, sem reentrega, com registro (RN-047); falha definitiva de processamento gera alerta e métrica (RN-048).
- **Aviso por WhatsApp (RN-028, CR-004):** a falha de envio não desfaz o fato de negócio; o Billing registra, reenvia e, persistindo a falha, gera alerta e métrica (RN-048). A chamada à Evolution API usa a credencial em segredo e não registra o telefone em log.

## 5. Audit

| Tabela | O que audita | Retenção |
|---|---|---|
| `os_status_historico` (OS) | Quem (usuário e perfil), quando e de qual para qual status em toda mudança de status da OS (RN-006) | Não definida; somente inserção |
| `clientes_correcoes_documento` (Registry) | Correção de CPF pelo administrador: quem, quando e valor anterior (RN-034) | Não definida; somente inserção |
| `execucao_eventos` (Execution, DynamoDB) | Histórico imutável de estados e fila, com origem e operador (hoje sempre `system`; alvo: usuário e perfil do token) | Não definida; somente inserção |
| `movimentos_estoque` (Supplies) | Ledger idempotente de todo movimento, com saldos antes e depois | Não definida |
| `requisicoes_compra.APROVADO_POR/APROVADO_EM` (Supplies) | Quem aprovou a compra (RN-060) | Junto ao registro |
| `avisos_whatsapp` (Billing, nome proposto) | Cada aviso por WhatsApp: evento de origem, destinatário, status, tentativas e último erro, **sem o telefone** (RN-028, CR-004); `FALHA_DEFINITIVA` gera alerta (RN-048) | Não definida |
| `outbox_events`, `processed_events` | Rastro de publicação e consumo | Política técnica; `FAILED` gera alerta (RN-048) |
| Logs JSON com `X-Correlation-Id` (todos) | Fluxo por correlação (RN-056, ADR-011) | **7 dias** para métricas (Prometheus) e logs (Loki) (RN-056, CR-008) |

## 6. Riscos aceitos e achados do baseline

| Item | Situação | Base |
|---|---|---|
| Seed de demonstração e administrador padrão em todos os ambientes, `repair-at-start` ativo | **Risco aceito** (senha padrão conhecida e dados de demo em produção) | ADR-003 |
| Infraestrutura do monólito com `destroy` | Informativo | ADR-002 |
| PII em claro e endpoints sem autenticação no Registry | Autenticação por perfil resolve o acesso; sem LGPD | ADR-007 |
| Função de login lendo o banco do Registry | Exceção à regra de banco próprio, limitada a UUID, CPF, nome, status e perfil do cliente e às colunas de login de `usuarios_equipe` (**exceção estendida pela CR-008**, mesma credencial somente leitura); mudança de esquema de cliente ou de equipe a afeta. **Hoje** a função lê outro banco (RDS do monólito) e a credencial não é comprovadamente somente leitura (§1.3) | ADR-012, ADR-018, CR-008; D-60, D-61 |
| Endpoint público do EKS aberto a 0.0.0.0/0 (o deploy pelo GitHub Actions precisa alcançar o cluster) | **Risco aceito** (projeto acadêmico, sem dados reais); o acesso segue protegido pela autenticação do EKS (IAM e access entries). Reavaliar se algum dado real for usado | ADR-022, CR-009 |
| Nome do cliente dentro do JWT | **Aceito** (dado fictício) | ADR-018, ADR-007 |
| Login sem limite de tentativas nem proteção contra enumeração por tempo | **Resolvido (RN-064, CR-008):** 5 tentativas erradas, bloqueio de 15 minutos, por CPF ou usuário e por origem (§1.4). **Riscos residuais propostos:** bloqueio por origem agrupa clientes atrás do mesmo NAT; bloqueio por CPF permite negar o login de um cliente ao digitar o CPF dele (aceitos pelo desenho da regra) | RN-064; `reverse/Serverless/` |
| Role OIDC do `mekano-shared-infra` com `AdministratorAccess`, usada por 6 repositórios e com confiança em qualquer ref (`repo:org/repo:*`) | **Não decidido** (risco de privilégio excessivo). Com o `mekano-shared-infra` só de referência (ADR-019, PEND-010), a role não é herdada: cada repositório de serviço cria a sua role OIDC (com a rede e o cluster compartilhados criados pelo repositório da OS, o deploy dos outros 4 serviços no cluster usa a role do próprio repositório, ADR-021), e o escopo mínimo (por repositório e por ref) deve ser definido nas tasks de infraestrutura | `reverse/SharedInfra/` (CAND-SHI-013, H-07); RN-055; ADR-019 |
| Role Terraform com `AdministratorAccess` e `cluster-admin` ao GitHub Actions no repositório K8s (arquivado) | Informativo; repositório arquivado e só de referência (ADR-019); não replicar o excesso de privilégio nos repositórios dos serviços | `reverse/Infra-K8s/` (PEND-K8S-005) |
| Perfis lidos do cadastro do cliente viram `groups` do token | **Resolvido (RN-062, CR-008):** o perfil do cliente é só `cliente`, valor único e não editável (CHECK no Registry, sem API de alteração); **não há risco de elevação por perfil** a partir do cadastro do cliente | RN-062, ADR-020 (ajustada) |
| Login da equipe e dos serviços sem limite de tentativas | **Resolvido (RN-064, CR-008):** o mesmo limite vale para usuário (equipe) e origem (serviços) (§1.4). **Novo, aceito (ADR-003):** o primeiro administrador nasce do seed com senha de demonstração conhecida (só hash no banco) | RN-063, RN-064, ADR-003 |
| Grafana público com senha de administrador padrão versionada | **Corrigir (RN-056, CR-008):** a senha do Grafana passa a ficar **em segredo fora do repositório**; a **senha exposta (versionada) é trocada** e tratada como comprometida; o **acesso é restrito** (sem acesso público) e a conta de administrador padrão é removida ou desativada. O ADR-003 e o ADR-007 não cobrem esta pilha, então **não há aceitação de risco**. **Retenção de 7 dias** para o Prometheus e o Loki (decidida na CR-008; limita o tempo de guarda de métricas e logs). Como restringir o acesso (rede privada, SSO ou usuários nomeados) e como rotacionar: decisão da task | `reverse/Observability/` (CAND-OBS-010, O-04); RN-056 |
| Alertas do Grafana com `noDataState: OK` | **Novo**: a ausência de dados passa como saudável; deve alertar (RN-056, RN-048) | `reverse/Observability/` (CAND-OBS-008) |
| Gateway sem authorizer (repo K8s) e authorizer previsto inexistente (`mekano-shared-infra`) | Lacuna até os serviços validarem o token (RN-046) | D-64 |
| Atraso de até 2 min na propagação de inativações do Registry para a OS | Aceito | ADR-008 |
| Webhook com verificação opcional de assinatura | **Corrigir** (RN-027) | D-12 |
| Credenciais estáticas de LocalStack `test/test` em perfis dev e compose | Só dev local | Execution §5 |
| Senha padrão do banco no perfil `prod` do Execution (`mekano`) | **Corrigir** (decisão técnica direta) | Execution §5 |

## 7. Cobertura das RNs de segurança

| RN | Destino |
|---|---|
| RN-046 | §1, §2, §4 (matriz completa por endpoint; herança do administrador; sem perfil financeiro; tokens emitidos pela função de login; status da OS autenticado; cliente só a própria OS e equipe qualquer OS) |
| RN-062 | §1, §1.1 (contrato do token; `groups` sempre `["cliente"]`, perfil único e não editável, CR-008), §1.3 (divergências do código), §3, §6 (risco de elevação por perfil resolvido) |
| RN-063 | §1, §1.2 (tokens de equipe e de serviço; usuário e senha no Registry, cadastro pelo administrador, primeiro administrador no seed, leitura pela função com a mesma credencial somente leitura, CR-008; identificador e segredo no Secrets Manager), §3, §4, §6 |
| RN-064 (CR-008) | §1, §1.3, §1.4 (limite de tentativas, bloqueio de 15 minutos), §3, §6 |
| RN-056 (CR-006, CR-008) | §3 (senha do Grafana em segredo), §5 (logs JSON com correlação), §6 (Grafana: senha em segredo, senha exposta trocada, acesso restrito, retenção de 7 dias; alertas com `noDataState: OK`); estado e alvo em `ARCHITECTURE.md` §6.1 |
| RN-050 (CR-006, CR-007, CR-008) | §6 (role OIDC por repositório de serviço; `mekano-shared-infra` só de referência, ADR-019; rede e cluster compartilhados criados pelo repositório da OS, ADR-021) |
| RN-037, RN-010, RN-011 (PEND-014a, CR-007) | §2.2 (`POST /internal/estoque/movimentos` só do almoxarife, sem herança do administrador) |
| RN-060, RN-037, RN-034, RN-001 | §2.2 (linhas exclusivas ou negadas; a baixa manual não é herdada pelo administrador) |
| RN-061 | §3 (telefone do cliente, formato, credencial da Evolution API e número da recepção) |
| RN-028 | §3, §4 e §5 (falha de envio: registro, reenvio e alerta; sem telefone no registro) |
| RN-027 | §1 (HMAC), §2.2 (webhook) |
| RN-015 | §4 (Simulações), §2.2 |
| RN-006 | §5 |
| RN-047, RN-048 | §4 (RN-048 também para a falha definitiva do aviso por WhatsApp) |
| RN-039 | §2.1 e §2.2 (Almoxarife) |
