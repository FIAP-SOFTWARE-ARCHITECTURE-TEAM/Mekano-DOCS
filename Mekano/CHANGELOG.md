# Change History

## 22/12/2026 — Observabilidade no cluster e tracing (CR-012)

### Added
- CR-012, ADR-026 e o cenário de rastreamento.

### Changed
- RN-056: pilha no cluster, com rastreamento distribuído.

## 22/12/2026 — Login por API do Registry (CR-011)

### Added
- CR-011, ADR-025 e as rotas 4.12 e 4.13.

### Changed
- RN-062 e RN-063: o login não acessa mais o banco do Registry.

### Removed
- Exceção de banco compartilhado (ADR-012).

## 21/12/2026 — Reembolso do gateway e métricas

### Added
- ADR-024: reembolso informado pelo Mercado Pago é registrado como estorno.

### Changed
- SECURITY §1: exceção para /q/metrics dentro do cluster; /q/openapi só em dev e teste.
- DATA_MODEL §2.5.1: atributo FINALIZACAO_EVENT_ID do Execution.
- Features RN-004-2 e RN-016-3: critérios da CR-010.

### Removed
- Nenhuma.

## 20/12/2026 — Estorno manual e cliente no orçamento (CR-010)

### Added
- CR-010.

### Changed
- RN-004: estorno manual gera evento e alerta à recepção.
- RN-016: orçamento manual obtém o cliente da OS.

### Removed
- Nenhuma.

## 20/12/2026 — Descoberta por tags e nomes (CR-009)

### Added
- CR-009.

### Changed
- RN-050: descoberta da rede e do cluster por tags e nomes, ambiente único e risco do endpoint (ADR-022, ADR-023).

### Removed
- Nenhuma.

## 20/12/2026 — Decisões da infraestrutura compartilhada

### Added
- ADR-022 (endpoint público do EKS aberto, risco aceito) e ADR-023 (ambiente único na AWS).

### Changed
- Nenhuma.

### Removed
- Nenhuma.

## 20/12/2026 — Charter confirmado

### Added
- Nenhuma.

### Changed
- PROJECT_CHARTER.md: status confirmed, HEADs dos 11 repositórios congelados, §7 e §9 alinhados às ADR-017, 019 e 021.

### Removed
- Nenhuma.

## 19/12/2026 — Dúvidas técnicas do fechamento (CR-008)

### Added
- RN-064 (limite de tentativas de login), CR-008 e ADR-021 (cluster compartilhado criado pela OS).

### Changed
- RN-028, RN-050, RN-052, RN-056, RN-062 e RN-063: redação detalhada pela CR-008.

### Removed
- Nenhuma.

## 19/12/2026 — Resolução das PEND-009 a PEND-014 (CR-007)

### Added
- CR-007, ADR-019 (infra por serviço) e ADR-020 (login lê perfis do cadastro).

### Changed
- RN-013, RN-028, RN-050, RN-052, RN-053, RN-062 e RN-063: redação detalhada pela CR-007.
- PEND-009 a PEND-014 resolvidas.

### Removed
- Nenhuma.

## 19/12/2026 — Ajustes do fechamento

### Added
- PEND-011 a PEND-014: rota do login, prioridade manual e estados na fila, Evolution API e telefone do seed, endpoint interno de estoque e perfis lidos pelo login. Eram pontos abertos só nos documentos técnicos.

### Changed
- §1 (fora do escopo) e §10: o login deixou de ser externo, conforme a ADR-017.

### Removed
- Nenhuma.

## 19/12/2026 — Reverse da fase 3 e decisões (CR-006)

### Added
- RN-062 (login do cliente por CPF e token) e RN-063 (tokens de equipe e de serviço).
- CR-006, ADR-017 (login no escopo; substitui a ADR-001) e ADR-018 (login lê também nome e status).
- PEND-009 (autenticação da equipe e dos serviços) e PEND-010 (papel do shared-infra e dos repositórios de infraestrutura).

### Changed
- RN-046 (emissor dos tokens) e RN-056 (observabilidade dos cinco serviços).

### Removed
- Nenhuma.

## 19/12/2026 — Confirmação das premissas (CR-005)

### Added
- CR-005.

### Changed
- RN-003, RN-013, RN-018, RN-020, RN-028, RN-038 e RN-043: redação detalhada pela CR-005.
- §4: Aguardando execução incluído nos status da OS.

### Removed
- Nenhuma.

## 19/12/2026 — Respostas às dúvidas da CR-003 (CR-004)

### Added
- CR-004.

### Changed
- RN-028 (falha de envio), RN-043 (recusa de reserva), RN-046 (almoxarife vê qualquer OS), RN-059 (Billing informa a liberação) e RN-061 (formato do telefone).

### Removed
- Nenhuma.

## 19/12/2026 — Telefone do cliente

### Added
- RN-061: telefone obrigatório no cadastro do cliente e número da recepção em configuração do Billing.

### Changed
- Nenhuma RN alterada.

### Removed
- Nenhuma.

## 19/12/2026 — Só pessoa física e demais decisões (CR-003)

### Added
- CR-003 e ADR-016 (só pessoa física, sem CNPJ). A ADR-015 passa a Superseded by ADR-016.

### Changed
- RN-028 (WhatsApp pela Evolution API), RN-030, RN-034, RN-041, RN-058 (sem CNPJ), RN-043, RN-044, RN-046 e RN-059.
- §2 (ator Administrador) e §8 (notificação por WhatsApp).

### Removed
- CNPJ de cliente e de fornecedor do escopo.

## 19/12/2026 — Respostas da tradução técnica (CR-002)

### Added
- CR-002: detalhes definidos na tradução técnica.
- ADR-015: só o cliente pessoa física faz login.

### Changed
- RN-011, RN-013, RN-014, RN-020, RN-022, RN-024, RN-028, RN-034, RN-044, RN-046 e RN-059: redação detalhada pela CR-002.
- Caso de uso do §7: o pagamento ocorre ao finalizar a OS.

### Removed
- Nenhuma.

## 19/12/2026 — Triagem das PEND-002 e PEND-004 a PEND-008

### Added
- RN-058: CPF e CNPJ válidos e únicos (da PEND-004).
- RN-059: prazo e cobrança dos adendos (da PEND-005).
- RN-060: administrador aprova compras (da PEND-006).
- ADR-012: função de login lê o banco do Registry (PEND-002).
- ADR-013: nota fiscal de serviço fora do escopo (PEND-007).
- ADR-014: estoque mínimo dispara apenas abaixo do mínimo (PEND-008).

### Changed
- Nenhuma RN alterada.

### Removed
- Nenhuma.

## 19/12/2026 — Decisão das PEND-001 e PEND-003

### Added
- RN-057: pausa da execução é interna e o tempo médio a inclui (promovida da PEND-001).
- CR-001: falha na cobrança compensa a finalização por evento (da PEND-003).

### Changed
- RN-014: redação alterada pela CR-001 (compensação por evento em vez de reversão direta).

### Removed
- Nenhuma.

## 19/12/2026 — Primeira promoção de regras confirmadas a RN

### Added
- RN-001 a RN-015: ordem de serviço (cancelamento, estados, finalização pela Execução, compensações, fila de execução).
- RN-016 a RN-029: orçamento e pagamento (orçamento automático, expiração de 72h, adendos, Mercado Pago, estorno, notificações, eventos).
- RN-030 a RN-035: cadastros (CPF e CNPJ, exclusão, inativação em cascata, correção de CPF, endereço).
- RN-036 a RN-045: estoque e compras (baixa por eventos, estoque mínimo, nota fiscal, requisição de compra).
- RN-046 a RN-051: segurança, comunicação entre serviços, Saga coreografada, infraestrutura própria, SQL e NoSQL.
- RN-052 a RN-056: qualidade e entrega (cobertura de 80%, SonarCloud, BDD, proteção da `main`, observabilidade).
- PEND-001 a PEND-008 em aberto (§11).
- ADR-001 a ADR-011 em `DECISIONS.md`.

### Changed
- Nenhuma RN alterada (primeira versão do documento).

### Removed
- Nenhuma.
