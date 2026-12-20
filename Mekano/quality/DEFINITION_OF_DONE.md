# Definition of Done — Mekano

> **Last updated:** 20/12/2026 (CR-008)
> **Derivado de:** `quality/TEST_STRATEGY.md`, RN-050, RN-052 a RN-056, RN-062 a RN-064, CR-007, CR-008 e specs/ACCEPTANCE_CRITERIA.md.

---

## Checklist (todos devem ser verdadeiros para considerar uma task "pronta")

### Código e revisão
- [ ] PR aberto contra `main` (ou a branch de integração do repositório); nada direto na `main` (RN-055)
- [ ] Código revisado por **pelo menos 1 aprovação** (RN-055)
- [ ] A task cita a(s) RN(s) de origem e o código/commit/PR mantém a rastreabilidade
- [ ] Nenhum arquivo de spec (REQUIREMENTS, specs/, analysis/) alterado pelo `gm-dev`; divergência de spec vira CR ou PEND, não edição

### Testes
- [ ] Testes unitários passando
- [ ] Testes de integração passando (outbox, consumidor idempotente e migrations quando a task toca nisso)
- [ ] Testes de API/contrato passando para os endpoints tocados (sucesso, 400, 401/403 por perfil, 404, 409 em `problem+json`)
- [ ] Cenários de `specs/ACCEPTANCE_CRITERIA.md` da(s) RN(s) cobertos por teste; cenários marcados **(em aberto)** não bloqueiam, mas ficam registrados
- [ ] **Cobertura do serviço ≥ 80%** e CI verde no gate de cobertura (RN-052). **Exceção (CR-008):** no repositório de observabilidade não há cobertura de 80%; o gate é `terraform validate`, formatação, lint e Sonar, todos verdes
- [ ] Task do fluxo de orçamento e pagamento do Billing: cenários **Cucumber** executáveis e passando (RN-054)

### Qualidade e segurança
- [ ] **SonarCloud: gate de qualidade aprovado** (RN-053)
- [ ] Sem alertas críticos de segurança (Sonar e dependências)
- [ ] Nenhum segredo, chave, token ou CPF no repositório nem nos logs (SECURITY §3)
- [ ] Endpoint novo ou alterado protegido conforme a matriz de perfis (SECURITY §2.2; inclui os tokens de equipe e de serviço, RN-063, CR-007)
- [ ] Task de login: o perfil do cliente é só `cliente` (RN-062); a tentativa errada é contada e o bloqueio de 15 minutos após 5 erradas é testado (RN-064, CR-008); CPF, usuário e senha fora de log
- [ ] Task de observabilidade: senha do Grafana em segredo fora do repositório, senha exposta trocada, acesso restrito e retenção de 7 dias (RN-056, CR-008)

### Observabilidade
- [ ] Serviço expõe `/q/metrics`, loga em JSON e propaga `X-Correlation-Id` nas tasks que tocam entrada, saída ou eventos (RN-056)
- [ ] Falha definitiva (outbox `FAILED`, DLQ) gera alerta e métrica (RN-048) quando a task toca mensageria

### Documentação e entrega
- [ ] Documentação do serviço atualizada (README com evidência de cobertura, RN-052; justificativa da Saga no README, ARCHITECTURE §3; Swagger/OpenAPI e Postman dos endpoints tocados)
- [ ] REQUIREMENTS, API_CONTRACTS e DATA_MODEL consistentes com o implementado (qualquer ajuste feito por quem é dono do documento)
- [ ] CHANGELOG.md atualizado quando a task altera requisito
- [ ] Infraestrutura da task (Terraform, manifestos K8s, filas, IAM) versionada **no repositório do próprio serviço** (RN-050); **rede e cluster só no repositório da OS** (ADR-021), e os demais serviços fazem deploy nele, em namespace próprio
- [ ] Task da Evolution API (Billing): schema próprio no banco do Billing e chave em segredo (RN-028, CR-008)
- [ ] `golmet validate` verde no workspace

### Não aplicável a este produto
- Teste E2E de interface e UI_SPEC (ADR-006: sem front-end).
- Testes de desempenho e carga: **sem meta definida** (TEST_STRATEGY L-09).

### Bloqueios conhecidos (a task não é "pronta" enquanto depender destes)
- ~~Perfis no cadastro do cliente (coluna, valores permitidos e quem altera)~~ **resolvido pela CR-008:** o perfil do cliente é só `cliente`, valor único e não editável (`specs/ARCHITECTURE.md` §9.2 item 12).
- ~~Gate de 80% de cobertura no repositório de observabilidade~~ **resolvido pela CR-008:** o gate é `terraform validate`, formatação, lint e Sonar (`specs/ARCHITECTURE.md` §9.2 item 13).
- Cadastro dos usuários da equipe: o administrador cadastra e o primeiro nasce do seed (CR-008). **Segue sem decisão:** troca e recuperação de senha, edição e inativação (`specs/ARCHITECTURE.md` §9.2 item 18); só a task que depende disso fica bloqueada.
- **Ordem de implantação (ADR-021):** a task de deploy de Billing, Execution, Registry e Supplies depende de a OS ter criado a rede e o cluster. A task de infraestrutura da OS vem primeiro.
- Interpretações do limite de tentativas de login (RN-064: contadores, `429` ou `401`, serviço só por origem, DynamoDB da função) são propostas a confirmar (`specs/ARCHITECTURE.md` §9.2 item 17).
