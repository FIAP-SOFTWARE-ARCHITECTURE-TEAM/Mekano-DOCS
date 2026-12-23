# Decisões — Mekano

## ADR-001: Autenticação do cliente por CPF com JWT fica fora do escopo

**Status:** Superseded by ADR-017
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** O monólito (`Mekano-API`) só tem login e senha para a equipe. O login do cliente por CPF com emissão de JWT dependia da função serverless da fase 3, que não está entre os repositórios do produto. Originou-se de pend. 002 (candidata bloqueante da engenharia reversa do legado, `reverse/legado/`, HEAD `Mekano-API@96d66e5`). Triagem em `meetings/2026-12-18-01.md`.
**Decision:** A autenticação do cliente por CPF e a emissão do JWT ficam fora do escopo desta documentação. Tratam-se como dependência externa e premissa do produto, sem criar RN.
**Consequences:** pend. 002 fechada como decisão, sem RN nem CR. O charter deve citar a dependência em §7/§9. Se a função serverless entrar no produto depois, a decisão deve ser revisada por um novo ADR que substitua este. Registrado como pendência do charter: ainda não foi decidido se os repositórios da fase 3 entram no produto.

## ADR-002: Ambiente de infraestrutura do monólito desligado de propósito

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** O arquivo `terraform/.infra-action` do `Mekano-API` contém `destroy`, e o próximo push na `main` destruiria o ambiente, sujeito à aprovação do ambiente `production` (achado do baseline de segurança, `quality/SECURITY_AUDIT_2026-12-17-2028.md`). Originou-se de pend. 010 (`reverse/legado/`, HEAD `Mekano-API@96d66e5`). Triagem em `meetings/2026-12-18-01.md`.
**Decision:** O `destroy` é intencional: a infraestrutura do monólito está desligada de propósito. É contexto de infraestrutura e não gera regra de negócio.
**Consequences:** pend. 010 fechada como decisão, sem RN nem CR. O achado de segurança correspondente passa a informativo. Qualquer retomada do ambiente do monólito exige novo ADR que substitua este.

## ADR-003: Seed de demonstração e administrador padrão aceitos em todos os ambientes

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** O monólito (`Mekano-API`) cria dados de demonstração e um administrador padrão também em produção, com `repair-at-start` ativo (`mekano-rest/src/main/resources/datasource-config.yml:20 @96d66e5`). O baseline de segurança sinalizou isso como achado de severidade média. Originou-se de pend. 009. Triagem em `meetings/2026-12-18-03.md`.
**Decision:** O seed e o administrador padrão permanecem em todos os ambientes, como risco aceito, por se tratar de projeto acadêmico e fictício, sem dados reais.
**Consequences:** pend. 009 fechada como decisão, sem RN nem CR. Risco aceito formalmente: senha padrão conhecida e dados de demo em produção. Se o produto passar a operar com dados reais, este ADR deve ser substituído por um novo que restrinja o seed a desenvolvimento.

## ADR-004: Código HTTP 409 para conflito de estado em todos os serviços

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** No Billing, aprovar e reprovar orçamento declaram 409 no contrato OpenAPI quando o status não permite a ação, mas o domínio devolve 422 (padrão do legado e do OS-Service). Originou-se de pend. 011 do BC Billing (`Mekano-Billing-Service-API@0e34086`). O operador pediu a leitura semântica e escolheu o padrão único para os 6 serviços. Triagem em `meetings/2026-12-18-05.md`.
**Decision:** Toda ação recusada porque o recurso está num estado que não a permite (transição de estado inválida) devolve **409 Conflict**. O 422 fica para dados válidos que violam uma regra de negócio que não depende do estado do recurso. Vale para os 6 serviços.
**Consequences:** O Billing deve corrigir o código para devolver 409, como o contrato já declara. O OS-Service, o Execution, o Registry, o Supplies e o monólito precisam alinhar os casos de transição de estado inválida (por exemplo, o cancelamento recusado hoje com 422). O catálogo de erros da especificação de API deve refletir esta regra. pend. 011 fechada como decisão, sem RN.

## ADR-005: Dados do monólito não são migrados para os microsserviços

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** No legado o pagamento vive na OS e o orçamento pertence à OS; no Billing o pagamento liga ao orçamento, e não há plano de migração no repositório. O ambiente do monólito está desligado (ADR-002) e o projeto é acadêmico. Originou-se de pend. 018 do BC Billing. Triagem em `meetings/2026-12-18-05.md`.
**Decision:** Não haverá migração de dados do monólito (`Mekano-API`) para os microsserviços. Os serviços começam com dados novos.
**Consequences:** pend. 018 fechada como decisão, sem RN nem CR. Vale como premissa para todos os BCs: nenhum PEND de migração de dados do legado precisa de plano. Se um dia for necessário preservar histórico, um novo ADR substitui este.

## ADR-006: Produto sem interface gráfica; fila e histórico consumidos via API

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** O Execution não tem interface para a fila e o histórico, e o produto não tem front-end (charter §4). Originou-se de pend. 014 do BC Execution (`Mekano-Execution-Service-API@45230a7`). Triagem em `meetings/2026-12-18-06.md`.
**Decision:** O produto expõe apenas APIs. A fila e o histórico de execução são consumidos via API e Swagger, sem interface gráfica.
**Consequences:** pend. 014 fechada como decisão, sem RN. Se um front-end entrar no escopo, um novo ADR substitui este e o produto passa a ter requisitos de interface.

## ADR-007: Dados fictícios, sem tratamento de LGPD

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** O Registry devolve CPF, e-mail, telefone e endereço completos em texto claro, em endpoints sem autenticação (baseline de segurança, `quality/SECURITY_AUDIT_2026-12-17-2028.md`). O charter registra que o produto não trata dados pessoais reais (`compliance: false`). Originou-se de pend. 012 do BC Registry (`Mekano-Registry-Service-API@2305a99`). Triagem em `meetings/2026-12-18-07.md`.
**Decision:** Todos os dados de cliente do Mekano são fictícios. O produto não aplica o checklist de LGPD e o charter mantém `compliance: false`.
**Consequences:** pend. 012 fechada como decisão, sem RN. A proteção de acesso aos dados fica pela autenticação com perfis já decidida. Se algum dado real passar a ser usado, este ADR deve ser substituído por um novo que ative `compliance: true` e o checklist de proteção de dados.

## ADR-008: Atraso do cache da OS sobre o catálogo é aceitável

**Status:** Accepted
**Date:** 18/12/2026
**Decider:** victor-souza-dev
**Context:** O cache da OS guarda peças e clientes por 60 segundos e serviços por 120 segundos, então um item recém-inativado no Registry pode ser aceito por alguns instantes. Originou-se de pend. 015 do BC Registry. Triagem em `meetings/2026-12-18-07.md`.
**Decision:** O atraso de até 2 minutos na propagação de inativações do Registry para a OS é aceitável.
**Consequences:** pend. 015 fechada como decisão, sem RN. Se a regra de inativação passar a exigir efeito imediato, um novo ADR substitui este.

## ADR-009: Execution usa DynamoDB como banco não relacional

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O enunciado da fase 4 exige ao menos um banco relacional e ao menos um não relacional. A varredura `reverse/FASE4_LACUNAS.md` mostrou que os 5 microsserviços usam só PostgreSQL. Comparados os domínios, o Execution é o único com acesso por chave (`osUuid`), fila ordenada por status e idade e histórico append-only, sem joins e com dados exclusivamente seus. Registry, Supplies, Billing e OS dependem de unicidade, transação e integridade referencial. Triagem em `meetings/2026-12-19-01.md`.
**Decision:** O Execution guarda a fila e o histórico de execução em DynamoDB, mantendo o outbox transacional. Os demais serviços permanecem em PostgreSQL.
**Consequences:** O Execution deixa de usar PostgreSQL e Flyway, o que exige mudança relevante de código e infraestrutura (Terraform do banco). O modelo da fila deve aguardar a decisão da pausa (Execution pend. 011, aberta). O produto passa a atender o requisito de SQL e NoSQL.

## ADR-010: Saga coreografada para as transações distribuídas

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O enunciado da fase 4 exige Saga com rollback e compensação, orquestrada ou coreografada, com a escolha documentada e justificada. A OS e o Execution já usam eventos com outbox e consumidor idempotente, mas a escolha nunca foi decidida; Registry e Supplies declaram "sem saga". Triagem em `meetings/2026-12-19-01.md`.
**Decision:** As transações distribuídas seguem Saga coreografada por eventos, sem orquestrador central. Cada etapa tem compensação por evento. A escolha e a justificativa são documentadas no README de cada serviço.
**Consequences:** Menor acoplamento entre serviços, ao custo de rastrear o fluxo por eventos. É preciso mapear as compensações por etapa e conciliar a decisão do legado de reverter a finalização quando a cobrança falha (rollback síncrono) com compensação por evento. Registry e Supplies devem atualizar a documentação que diz "sem saga".

## ADR-011: Prometheus e Grafana contam como observabilidade equivalente

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O enunciado cita Datadog ou New Relic como exemplos de observabilidade da fase 3. Nenhum dos dois aparece nos 6 repositórios; o legado e quatro microsserviços usam métricas Prometheus e o legado tem dashboards e alertas no Grafana. A stack central fica num repositório externo não verificado. Triagem em `meetings/2026-12-19-01.md`.
**Decision:** Prometheus e Grafana são aceitos como ferramenta equivalente. Todos os microsserviços devem expor métricas, logs JSON e correlation id.
**Consequences:** Não há migração para Datadog ou New Relic. O Billing precisa ganhar métricas, e os microsserviços replicam logs JSON e correlation id do legado. A stack externa ainda precisa ser verificada.

## ADR-012: A função de login lê o banco do Registry

> **Substituída pela ADR-025 em 22/12/2026.**

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O login por CPF é uma função externa (ADR-001) e precisa achar o cliente; a regra de banco próprio por serviço (RN-051) vale para os microsserviços do produto. Triagem em `meetings/2026-12-19-04.md`.
**Decision:** A função de login lê diretamente o banco do Registry, em vez de o Registry expor uma busca por CPF.
**Consequences:** Exceção consciente à separação entre bancos. A função deve usar credencial somente leitura limitada à consulta de clientes, e qualquer mudança no esquema de cliente no Registry passa a afetar a função. A PEND-002 fica fechada.

## ADR-013: Nota fiscal de serviço fora do escopo

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O mapa de processos do curso cita a emissão de nota fiscal ao entregar o veículo, mas nenhum serviço a implementa. Triagem em `meetings/2026-12-19-04.md`.
**Decision:** A emissão de nota fiscal de serviço não entra como requisito do produto.
**Consequences:** Nenhum serviço de emissão será construído. O item do charter (§9) permanece como registro histórico; o charter não foi alterado por esta decisão.

## ADR-014: Estoque mínimo dispara apenas abaixo do mínimo

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** A decisão da RN-038 diz que a solicitação abre quando o saldo fica abaixo do mínimo, e a linguagem ubíqua do curso diz que abre quando o saldo atinge ou fica abaixo. Triagem em `meetings/2026-12-19-04.md`.
**Decision:** Vale a regra "abaixo do mínimo", como o código já faz.
**Consequences:** A RN-038 não muda. A divergência com a linguagem ubíqua do curso fica registrada aqui, e os testes do Supplies devem usar o critério "abaixo".

## ADR-015: Só o cliente pessoa física faz login

**Status:** Superseded by ADR-016
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O login por CPF é uma função externa que lê o cadastro de clientes do Registry (ADR-001, ADR-012). A RN-030 permite cliente empresa (CNPJ). Pergunta 7 da tradução técnica, respondida em `meetings/2026-12-19-05.md`.
**Decision:** Somente a pessoa física faz login, por CPF. O cliente empresa existe no cadastro, mas não acessa o sistema por conta própria.
**Consequences:** A função de login não precisa ler CNPJ nem tipo de pessoa, e a credencial somente leitura da ADR-012 fica limitada às colunas do login por CPF.

## ADR-016: O produto trata só pessoa física, sem CNPJ

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** A ADR-015 deixava o cliente empresa fora do login, mas ele continuava no cadastro (RN-030). Ao perguntar quem aprovaria e pagaria por ele, o operador decidiu que o produto não deve lidar com CNPJ. Respostas em `meetings/2026-12-19-06.md`.
**Decision:** O cliente é sempre pessoa física, com CPF. Não há cliente pessoa jurídica nem CNPJ de fornecedor na nota fiscal.
**Consequences:** Substitui a ADR-015 (que só tirava o login do cliente empresa). RN-030, RN-034, RN-041 e RN-058 foram ajustadas pela CR-003. O código de Registry e Supplies que já usa CNPJ ou tipo de pessoa deve ser removido ou ignorado, e o modelo de dados perde `CNPJ`, `TIPO_PESSOA` e `FORNECEDOR_CNPJ`.

## ADR-017: O login por CPF entra no escopo, com o Mekano-Serverless como repositório canônico

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** A ADR-001 tratava o login por CPF com JWT como função externa e fora do escopo. A engenharia reversa dos repositórios da fase 3 mostrou que a função tem código, CI e infraestrutura próprios no Mekano-Serverless, e uma cópia idêntica em mekano-shared-infra/lambdas/auth. Respostas em `meetings/2026-12-19-10.md`.
**Decision:** O login entra no escopo do produto. O Mekano-Serverless é o repositório canônico, e a cópia no mekano-shared-infra é espelho. A função emite os tokens de cliente, de equipe e de serviço, e os claims são os que o código já emite (perfil em `groups`, UUID em `sub`, emissor e público `mekano-api`).
**Consequences:** Substitui a ADR-001. Surgem as RN-062 e RN-063 e tasks no Mekano-Serverless. Os specs deixam de esperar o perfil CLIENTE e o claim clienteUuid. A autenticação da equipe e dos serviços fica na PEND-009.

## ADR-018: O login lê também nome e status do cliente

**Status:** Accepted (ajustada pela ADR-020)
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** A ADR-012 e a ADR-016 limitavam a leitura do login a UUID, CPF e IS_ACTIVE, mas o código lê também o nome e o status do cliente e grava o nome no token. Respostas em `meetings/2026-12-19-10.md`.
**Decision:** A decisão é ampliada: o login pode ler UUID, CPF, nome e status do cliente, e o token leva o nome. O perfil cliente é fixo no token.
**Consequences:** Ajusta a ADR-012 sem substituí-la (a credencial continua somente leitura e o banco lido continua sendo o do Registry). O código que procura o banco do monólito e a view que só existe no legado precisam mudar. O que fazer com a coluna de perfis que o código lê não foi decidido.

## ADR-019: Cada serviço provisiona a sua infraestrutura; o shared-infra é só referência

**Status:** Accepted (ajustada pela ADR-021)
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** O reverse dos repositórios da fase 3 mostrou o mekano-shared-infra (base comum e uma stack por serviço) e os repositórios arquivados Mekano-Infrastructure-K8s e Mekano-Infrastructure-Database, que servem só ao monólito. A PEND-010 perguntava o papel de cada um. Respostas em `meetings/2026-12-19-11.md`.
**Decision:** Cada repositório de serviço provisiona toda a sua infraestrutura e o seu banco, inclusive rede e cluster. O mekano-shared-infra e os dois repositórios arquivados servem só de referência e de histórico.
**Consequences:** Reforça a RN-050 e a RN-051. As tasks de infraestrutura ficam em cada serviço. O que existir de útil no shared-infra e no repositório K8s (por exemplo, os manifestos da Evolution API) é reaproveitado por cópia. A branch canônica do shared-infra deixa de importar.

## ADR-020: O login lê e usa os perfis do cadastro do cliente

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** A ADR-018 dizia que o perfil do cliente é fixo no token, mas o código do login lê a coluna de perfis (roles). Respostas em `meetings/2026-12-19-11.md` (PEND-014).
**Decision:** A função de login lê os perfis do cadastro do cliente e os usa para montar o token.
**Consequences:** Ajusta a ADR-018 no ponto do perfil fixo. O cadastro de cliente do Registry precisa guardar perfis, o que nenhuma RN define; isso é uma lacuna a tratar na tradução técnica.

## ADR-021: Cluster compartilhado, criado pelo repositório da OS

**Status:** Accepted
**Date:** 19/12/2026
**Decider:** victor-souza-dev
**Context:** A ADR-019 dizia que cada serviço provisiona toda a sua infraestrutura, inclusive rede e cluster. Ao ver o custo de um cluster por serviço na AWS, o operador escolheu compartilhar. Respostas em `meetings/2026-12-19-12.md`.
**Decision:** A rede e o cluster são criados pelo repositório da OS (Mekano-OS-Service-API) e compartilhados. Cada um dos outros quatro serviços faz o deploy nele, com namespace, banco e pipeline próprios. O mekano-shared-infra e os repositórios arquivados continuam só como referência.
**Consequences:** Ajusta a RN-050 e a ADR-019 (sai a exigência de rede e cluster próprios por serviço). Os serviços passam a depender do repositório da OS para a infraestrutura de rede e cluster, o que acopla a ordem de implantação.

## ADR-022: Endpoint público do EKS aberto, como risco aceito

**Status:** Accepted
**Date:** 20/12/2026
**Decider:** victor-souza-dev
**Context:** O Terraform do cluster compartilhado (RN-050-13, ADR-021) deixa o endpoint público do EKS aberto a 0.0.0.0/0, porque o deploy pelo GitHub Actions precisa alcançar o cluster. Resposta do operador na sessão de desenvolvimento de 20/12/2026.
**Decision:** O endpoint fica aberto como risco aceito do projeto acadêmico, sem dados reais. O acesso continua protegido pela autenticação do EKS (IAM e access entries).
**Consequences:** Superfície de ataque maior que a de um endpoint restrito. Reavaliar se algum dado real for usado (charter §5, compliance). Mesmo padrão das ADR-003 e ADR-007.

## ADR-023: Um único ambiente na AWS

**Status:** Accepted
**Date:** 20/12/2026
**Decider:** victor-souza-dev
**Context:** Os nomes mekano-vpc e mekano-eks do Terraform não têm sufixo de ambiente, então cabe um ambiente por conta AWS. Resposta do operador em 20/12/2026.
**Decision:** O produto tem um único ambiente na AWS, com uma VPC e um cluster para todos os serviços.
**Consequences:** Reduz o custo na AWS e basta para a avaliação dos professores. Não há separação entre dev e prod: o deploy automático e os testes manuais compartilham o mesmo ambiente.

## ADR-024: Reembolso informado pelo Mercado Pago é registrado como estorno

**Status:** Accepted
**Date:** 21/12/2026
**Decider:** victor-souza-dev
**Context:** O review do Billing (21/12/2026) mostrou que o aviso de reembolso do Mercado Pago (status `refunded`) falhava com erro e nunca chegava ao Billing, porque o pedido só aceita ser estornado a partir de PAGO. Relacionada à RN-004 e à RN-026.
**Decision:** Quando o gateway informa `refunded` para um pedido PAGO, o Billing marca o pedido como ESTORNADO e emite `PagamentoEstornado`, de forma idempotente. Se o pedido ainda não estava pago, o aviso é ignorado com log, sem erro e sem desfazer a transação. O aviso nunca falha por esse motivo.
**Consequences:** Um reembolso feito direto no painel do Mercado Pago passa a refletir no Billing e na OS. O comportamento complementa a RN-004 sem alterá-la, por isso não exige CR.

## ADR-025: O login consulta o Registry por API

**Status:** Accepted
**Date:** 22/12/2026
**Decider:** victor-souza-dev
**Context:** A ADR-012 permitia que a função de login lesse o banco do Registry. A fase 4 proíbe o acesso de um serviço ao banco de outro. CR-011.
**Decision:** A função de login usa rotas internas do Registry: `POST /internal/auth/clientes/consulta` e `POST /internal/auth/equipe/verificacao`, aceitas só com o perfil `service:auth`. O CPF vai no corpo, nunca na URL. A conferência da senha da equipe acontece no Registry. Se o Registry estiver indisponível, o login responde 503. Substitui a ADR-012 e ajusta as ADR-018 e ADR-020 quanto à forma de leitura.
**Consequences:** A exceção de banco compartilhado deixa de existir e o usuário de banco somente leitura não é mais necessário. O login passa a depender do Registry no ar, e a função precisa alcançar o Registry pela rede.

## ADR-026: Pilha de observabilidade no cluster, com Grafana Tempo

**Status:** Accepted
**Date:** 22/12/2026
**Decider:** victor-souza-dev
**Context:** A pilha rodava em AWS ECS e coletava só o monólito; os cinco serviços rodam no EKS e nenhum tinha rastreamento distribuído. CR-012.
**Decision:** Prometheus, Grafana, Loki, Alloy e Tempo passam a ser manifestos Kubernetes do repositório de observabilidade, no namespace `observability`. O Prometheus descobre os serviços pelo cluster. Os serviços enviam traces por OTLP, e o contexto do trace acompanha as mensagens. O Grafana não fica público: o acesso é por port-forward. A ADR-011 continua valendo.
**Consequences:** Dá para validar e demonstrar no cluster local. O Terraform de ECS deixa de ser usado. A pilha divide os nós com os serviços e precisa de volumes persistentes.
