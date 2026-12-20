# specs — downstream técnico do Mekano

Tradução técnica de `REQUIREMENTS.md` (RN-001 a RN-064, CR-001, CR-002, CR-003, CR-004, CR-005, CR-006, CR-007, CR-008; ADR-016, que substitui a ADR-015; ADR-017, que substitui a ADR-001; ADR-018, que amplia a ADR-012 e é ajustada pela ADR-020; ADR-019, infraestrutura por serviço, ajustada pela ADR-021: rede e cluster compartilhados, criados pelo repositório da OS), organizada por serviço dentro de cada arquivo:

| Artefato | Conteúdo |
|---|---|
| `DATA_MODEL.md` | Tabelas dos 4 serviços PostgreSQL e das 4 tabelas DynamoDB do Execution; coluna de perfil do cliente (só `cliente`, CHECK de valor único, CR-008), cadastro de usuários da equipe no Registry (propostos, CR-007, CR-008), schema da Evolution API no banco do Billing e tabela de tentativas de login da função (DynamoDB, proposta, RN-064) |
| `API_CONTRACTS.md` | REST por serviço, catálogo de eventos (inclui a falha de cobrança da CR-001 e o refazer orçamento da CR-004; itens da OS com orçamento de origem, CR-005), avisos por WhatsApp, enums; função de login: `POST /auth/token`, rotas propostas de equipe e de serviço (CR-007) e limite de tentativas (`429`, CR-008); cadastro de usuários da equipe no Registry (`POST /usuarios-equipe`, proposto, CR-008) |
| `ERROR_CATALOG.md` | Erros 400, 404, 409, 422 e 401/403/429/5xx (ERR-018, ERR-079, ERR-080 e ERR-081 propostos pela CR-008) |
| `ARCHITECTURE.md` | Stack, diagramas, Saga e compensação, qualidade e entrega, Evolution API no Billing, divergências, decisões da CR-002 a CR-008 (§9.1; a CR-008 está nos itens 51 a 57) e pontos em aberto (§9.2: os itens 12 a 16 foram resolvidos pela CR-008; seguem abertos o 17, interpretações do limite de tentativas, o 18, manutenção dos usuários da equipe, e o 19, dependência da função de login e da observabilidade em relação ao cluster da OS; a §9.3 aponta as dúvidas novas) |
| `SECURITY.md` | Autenticação (login por CPF e tokens de equipe e de serviço, RN-062, RN-063 e RN-064: perfil do cliente só `cliente`; usuário e senha no Registry, cadastrados pelo administrador; identificador e segredo no Secrets Manager; limite de 5 tentativas com bloqueio de 15 minutos), matriz de perfis por endpoint, dados sensíveis, auditoria, riscos de observabilidade e infraestrutura (CR-006, CR-007, CR-008) |
| `ACCEPTANCE_CRITERIA.md` | Cenários Given-When-Then por RN |

Glossários em `../glossaries/`.

**UI_SPEC.md: não se aplica.** O produto não tem front-end (ADR-006). Ver `ARCHITECTURE.md` §10.
