---
status: confirmed
legado: true
sistema_existente: true
---
# Project Charter — Mekano

## 1. Identificação

| Campo | Valor |
|---|---|
| Nome do projeto | Mekano |
| Cliente / contratante | Não há cliente real. Projeto fictício da pós-graduação em Arquitetura de Software (FIAP / PosTech), avaliado pelos professores |
| Demanda (tracker externo) | — |
| Repositórios | `Mekano-API`, `Mekano-OS-Service-API`, `Mekano-Billing-Service-API`, `Mekano-Execution-Service-API`, `Mekano-Registry-Service-API`, `Mekano-Supplies-Purchase-Request-Service-API`, `Mekano-Serverless`, `Mekano-Infrastructure-K8s`, `Mekano-Infrastructure-Database`, `Mekano-infrastructure-Observability`, `mekano-shared-infra`, `Mekano-DOCS` |
| Data de início | 17/05/2026 (data de criação da organização no GitHub, indicada pelo operador) |

### §1.1 Repos

| Repo | Branch | HEAD |
|---|---|---|
| ../../Mekano-API | main | 96d66e5 |
| ../../Mekano-OS-Service-API | develop | b368afb |
| ../../Mekano-Billing-Service-API | main | 0e34086 |
| ../../Mekano-Execution-Service-API | main | 45230a7 |
| ../../Mekano-Registry-Service-API | main | 2305a99 |
| ../../Mekano-Supplies-Purchase-Request-Service-API | main | 1b286b3 |
| ../../Mekano-Serverless | main | e1d22b8 |
| ../../Mekano-Infrastructure-K8s | main | 6850983 |
| ../../Mekano-Infrastructure-Database | main | 0a0abb2 |
| ../../Mekano-infrastructure-Observability | main | 7ca89b9 |
| ../../mekano-shared-infra | develop | f5e0fc4 |
| github.com/FIAP-SOFTWARE-ARCHITECTURE-TEAM/Mekano-DOCS | main | (repositório vazio) |

Os HEADs dos seis primeiros repositórios foram lidos em 17/12/2026 e reconferidos em 19/12/2026 (sem alteração, sem mudanças locais). Os cinco repositórios seguintes foram clonados e analisados no reverse em 19/12/2026 (o `mekano-shared-infra` na branch `develop`). O `Mekano-DOCS` está vazio, sem commit, e vive só no GitHub. Os HEADs foram congelados na confirmação do charter em 20/12/2026, após nova conferência (sem alteração, sem mudanças locais). `Mekano-API`, `Mekano-Infrastructure-K8s` e `Mekano-Infrastructure-Database` estão arquivados no GitHub.

## 2. Contexto

O Mekano é a oficina mecânica fictícia usada como caso ao longo do curso de Arquitetura de Software. Uma oficina de médio porte, especializada em manutenção de veículos, cuidava de tudo com anotações manuais e planilhas: recebia o carro, fazia o diagnóstico, executava o serviço e entregava o veículo. Isso gerava prioridades erradas no atendimento, peças e insumos fora de controle, clientes sem saber em que pé estava o serviço e histórico de clientes e veículos perdido.

O trabalho da turma foi dar a essa oficina um sistema integrado, em quatro etapas. Primeiro veio um MVP monolítico, com ordens de serviço, clientes, veículos e estoque. Depois, o mesmo sistema foi levado para a nuvem, com segurança por CPF, observabilidade e infraestrutura como código. Na etapa mais recente, a oficina cresceu para várias filiais, e o monólito foi dividido em microsserviços independentes (ordem de serviço, cobrança, execução, cadastros e suprimentos), coordenados por Saga.

Este charter documenta esse sistema já construído, para que requisitos, decisões e rastreabilidade fiquem registrados num único lugar e sirvam de base para evoluir e defender o trabalho diante dos professores.

## 3. Objetivo

Entregar e documentar uma plataforma de atendimento e execução de serviços para a oficina Mekano, com:

- Ordens de serviço acompanháveis pelo cliente de ponta a ponta.
- Orçamento, aprovação e pagamento integrados.
- Controle de peças, insumos e reposição de estoque.
- Consistência entre os serviços nas transações críticas, com compensação em caso de falha.

Critério de sucesso: atender aos requisitos obrigatórios dos Tech Challenges das fases 1 a 4 e ser aprovado na avaliação dos professores.

## 4. Escopo

Dentro do escopo:

- Criação e acompanhamento da Ordem de Serviço (OS). Identificação do cliente por CPF (o produto não trata CNPJ, ADR-016), cadastro de veículo, serviços e peças, orçamento automático e aprovação pelo cliente.
- Status da OS: Recebida, Em diagnóstico, Aguardando aprovação, Em execução, Finalizada e Entregue, com consulta do cliente via API.
- Adendos de orçamento durante a execução (novos problemas encontrados), aprovados ou recusados pelo cliente.
- Cadastros administrativos: clientes, veículos, serviços e peças/insumos, com controle de estoque.
- Gestão de peças e suprimentos: solicitação de peças ao almoxarifado, baixa de estoque, estoque mínimo e solicitação de compra automática ou sob demanda.
- Cobrança: orçamento, registro e verificação de pagamentos (integração com Mercado Pago) e atualização da OS após o pagamento.
- Fila de execução e produção da OS, com comunicação da finalização ao serviço de OS.
- Autenticação por CPF com JWT e proteção das rotas sensíveis.
- Saga para as transações distribuídas, com rollback e compensação.
- Observabilidade: logs estruturados, métricas, dashboards e alertas.
- Qualidade: testes com cobertura mínima de 80% por serviço, ao menos um fluxo completo com BDD e análise de qualidade no CI.
- Entregáveis acadêmicos: documentação DDD (Event Storming e linguagem ubíqua), documentação de arquitetura (diagramas, RFCs e ADRs), README por repositório e vídeos de demonstração.

Fora do escopo:

- Front-end. Ainda não existe e não faz parte desta etapa.
- Cliente real, contrato comercial ou operação em produção de verdade.
- Emissão de nota fiscal de serviço. O mapa de processos prevê o passo, mas a emissão está fora do escopo (ADR-013).

## 5. Tipo de projeto

- [ ] Sistema novo (greenfield)
- [x] Evolução / migração de um sistema existente (monólito para microsserviços)
- [ ] Integração com terceiros
- [x] Documentação de um sistema existente (sistema já construído, sem operação real)

**Legado:** ✅ Sim. O monólito `Mekano-API` é o sistema que os microsserviços substituem (`legado: true`).
**Sistema existente:** ✅ Sim. O código das fases 1 a 4 já existe nos repositórios (`sistema_existente: true`).

**Compliance:** ❌ Não. O projeto é acadêmico e fictício, sem dados pessoais reais tratados (decisão do operador em 17/12/2026). Reavaliar se algum dado real for usado.

## 6. Partes interessadas

| Papel | Nome | Contato |
|---|---|---|
| Avaliadores (PO / negócio) | Professores da pós-graduação em Arquitetura de Software da FIAP | Via Portal do Aluno / Discord |
| Time de desenvolvimento | Conrado Moura, Elias Ferreira, Giovanni Brasil, Roger Toledo e Victor Souza | — |
| Líder técnico | Victor Souza | — |

## 7. Premissas

- Não há cliente real: os professores avaliam a entrega com base nos enunciados dos Tech Challenges.
- Os enunciados e materiais das aulas (DDD, Event Storming, requisitos, DoR/DoD) em `C:\Users\victo\Downloads\FIAP` são a fonte dos requisitos.
- Cada microsserviço tem repositório, pipeline e banco de dados próprios, com rede e cluster compartilhados criados pelo repositório da OS (ADR-021), e nenhum serviço acessa o banco de outro (exceto a leitura do Registry pela função de login, ADR-012).
- Pagamentos usam o Mercado Pago.
- O Mekano é um produto único composto por todos os repositórios listados em §1.

## 8. Riscos iniciais

- **Requisitos implícitos no código:** como o sistema foi construído antes desta documentação, parte das regras só existe no código. Probabilidade alta, impacto médio. Mitigação: engenharia reversa com candidatas de regra confirmadas pelo operador.
- **Divergência entre monólito e microsserviços:** o `Mekano-API` e os serviços podem ter regras duplicadas ou conflitantes. Probabilidade média, impacto alto. Mitigação: mapear no reverse e decidir a regra vigente via `gm-clarify`.
- **Requisitos das fases 1 a 4 em documentos separados:** pode haver conflito entre fases. Probabilidade média, impacto médio. Mitigação: consolidar em `REQUIREMENTS.md`, com a fase mais recente prevalecendo, salvo decisão em contrário.
- **Prazo acadêmico:** as entregas têm datas fixas. Impacto alto. Mitigação: priorizar o que os enunciados exigem.

## 9. Dependências e questões em aberto

- **Mercado Pago:** serviço externo usado na cobrança. Ambiente de teste (sandbox), com credenciais em segredo da infraestrutura e nunca no repositório (decisão do operador em 19/12/2026).
- **Fase 3:** os repositórios da função serverless, da infraestrutura Kubernetes, da infraestrutura do banco, da observabilidade, da infraestrutura compartilhada e da documentação entram no produto (decisão do operador em 19/12/2026) e estão listados em §1.1. O `Mekano-Serverless` (função de login) entra no escopo e é a fonte canônica do login (ADR-017, que substitui a ADR-001). A infraestrutura de rede e cluster é criada pelo repositório da OS e compartilhada (ADR-021); o `mekano-shared-infra` e os repositórios arquivados de infraestrutura servem só de referência (ADR-019).
- **Mekano-API:** será desativado ao final (decisão do operador em 19/12/2026), e já está arquivado no GitHub.
- **Nota fiscal:** fora do escopo (ADR-013).
- **Data de início e grupo:** definidos em §1 e §6. Os contatos dos integrantes não foram registrados aqui porque o repositório de documentação pode ser público.
- **Fontes de requisitos a ler no reverse/requisitos:** `Fluxos.md`, `Linguagem_ubiqua.md`, `Documentacao_Processos.md` e os PDFs das aulas 01 a 09.
