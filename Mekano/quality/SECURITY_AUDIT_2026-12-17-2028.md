# SECURITY AUDIT — Mekano (6 repositórios)

- date: 2026-12-17-2028 · mode: baseline (leve)
- base: packs/techminds/domains/security-review/KNOWLEDGE.md v1.1.0 (proxima_revisao 2027-06-09)
- scope: Mekano-API @96d66e5, Mekano-OS-Service-API @b368afb, Mekano-Billing-Service-API @0e34086, Mekano-Execution-Service-API @45230a7, Mekano-Registry-Service-API @2305a99, Mekano-Supplies-Purchase-Request-Service-API @1b286b3. Código Java, Terraform, k8s, GitHub Actions, properties/compose. Exclusões: testes, `target`, `node_modules`, repos da fase 3 (Lambda de CPF, infra K8s, infra de banco).
- método: grep dirigido por anti-padrões (AP-01..AP-08) mais leitura de contexto e cruzamento com a camada `reverse/` (330+605+387+461+282+292 âncoras já verificadas). Não é scanner. Sem varredura de CVE de dependências. Sem LGPD (decisão do operador, charter §5).
- summary: 13 findings — Critical: 4 · High: 4 · Medium: 4 · Low: 1

## Findings

### Critical

1. Mekano-Billing-Service-API (todos os resources `billing-rest/**`, 19 endpoints, nenhum `@RolesAllowed`/`@PermitAll`) — P-03 / AP-02 — Critical — API de orçamento e pagamento 100% sem autenticação/autorização (aprovar/reprovar orçamento, confirmar pagamento, criar/cancelar pedido no Mercado Pago, consultar POS/lojas); a doc do repo trata auth como pendente (reverse/Billing PEND-007) — exigir JWT + roles (confirmar pagamento só admin/financeiro) e default deny.
2. Mekano-Execution-Service-API (resources `execution-rest/**`, 17 endpoints, sem dependência de segurança) — P-03 / AP-02 — Critical — fila e execução (iniciar, pausar, finalizar, reprocessar, prioridade) abertas a qualquer chamador; mecânico é UUID opaco vindo do cliente — adicionar autenticação, authZ por papel e identidade do operador vinda do token.
3. Mekano-OS-Service-API/os-rest/src/main/java/com/fiap/mekano/os/rest/api/OrdemDeServicoResource.java:69,80 (12 ocorrências) — P-03 / AP-02 — Critical — todos os `@RolesAllowed` estão comentados; só `/{id}/status` é `@PermitAll`, logo cancelar, entregar e editar OS ficam abertos sem credencial; docs afirmam roles ativas (reverse/OS-Service U-001) — reativar roles e propagar token de serviço do Execution/Billing antes (hoje o Execution não envia Authorization).
4. Registry (`ClienteResource.java:60`, 25 ocorrências comentadas) e Supplies (`EstoqueResource.java:47`, 13 ocorrências comentadas) — P-03 / AP-02 — Critical — cadastros (inclusive dados pessoais de cliente) e movimentos de estoque (`/internal/estoque/movimentos`) sem authZ; qualquer um reserva, consome ou libera estoque e lê/edita clientes — reativar roles e definir token de serviço `service:estoque`/`service:supplies-purchase`, hoje inexistente.

### High

5. Mekano-Billing-Service-API/billing-application/src/main/java/com/fiap/mekano/billing/application/service/pedidopagamento/MercadoPagoWebhookService.java:60-66 (e `application.properties:42`) — P-04 / AP-05 — High — webhook fail open: sem segredo configurado (default vazio) ou sem cabeçalho `x-signature` a validação é pulada (`return`); mitigado só porque o serviço reconsulta o gateway — falhar fechado (rejeitar sem assinatura em produção) e tornar o segredo obrigatório.
6. Mekano-API/terraform/.infra-action:1 + Mekano-API/.github/workflows/cd.yml:47-50 — P-05 — High — o arquivo contém `destroy`; o próximo push em `main` destrói a stack (protegida só pela aprovação do ambiente `production`) — restaurar `apply` ou remover o gatilho por arquivo, e não versionar a ação de destruição.
7. Mekano-OS-Service-API (consumer SQS) + Supplies (`/internal/estoque/movimentos`) — P-10 / AP-08 — High — reserva de estoque aceita saldo negativo (201 sem 409) e a OS chama o Supplies em laço dentro de transação local, sem compensação; `ExecucaoFinalizada` é descartada pela OS, deixando OS em EM_EXECUCAO sem consumo de peças nem cobrança (reverse/Supplies PEND-001/010, OS PEND-001/003) — validar saldo na reserva, tornar o consumo transacional/compensável e consumir `ExecucaoFinalizada`.
8. Mekano-Billing-Service-API (pend. 009 do reverse) — P-10 / AP-08 — High — dois caminhos de pagamento (manual e QR Mercado Pago) para o mesmo orçamento permitem pagamento duplicado; contrato `PagamentoConfirmadoEvent` incompatível com `PagamentoConfirmado` da OS (sem `eventId`), então a entrega nunca é liberada por esse caminho — unicidade de pagamento por orçamento e alinhar o contrato.

### Medium

9. Mekano-Execution-Service-API/execution-rest/src/main/resources/application.properties:61 e Mekano-Registry-Service-API/registry-rest/src/main/resources/application.properties:30 — P-05 — Medium — `quarkus.http.cors.origins=*` sem separação por ambiente; Swagger/OpenAPI sempre publicado (Billing `application.properties:25-27`, Registry, Execution) — restringir origens por perfil e desligar a UI em produção.
10. Billing `terraform/database/rds.tf:74`, Registry `terraform/database/rds.tf:100`, Supplies `terraform/database/rds.tf:100`; Registry/Supplies `.github/workflows/infra-database.yml:123,133-134` — P-05 — Medium — segredo do banco com `recovery_window_in_days = 0`; `db_deletion_protection=false` e `db_skip_final_snapshot=true` nos workflows; backup com retenção 0 (reverse); senha gerada por `random_password` fica no state do Terraform — reativar proteção/backup para produção e proteger o state.
11. Billing `k8s/base/deployment.yaml:23`, OS `k8s/base/deployment.yaml:27`, `cd.yml:61`/`:108` (Billing, OS, Mekano-API), `docker-compose*.yml:72,95` (Evolution API `:latest`) — P-06 / AP-06 — Medium — imagens `:latest` sem digest/tag imutável; sem triagem de CVE/SBOM nos pipelines — fixar tag por SHA/digest e adicionar varredura de dependências e imagem.
12. Mekano-API (Flyway: `db/seed` em todos os perfis, migrate+repair no startup em prod; admin padrão semeado por migration — reverse/legado, U de seed) e Registry (seed V5, U-006) — P-05 — Medium — conta admin e dados demo semeados em produção — separar seed por perfil e forçar troca/rotação de credencial inicial.

### Low

13. `.env.example` e `docker-compose.yml` dos 6 repos (ex.: Billing `.env.example:4`, `docker-compose.yml:7`; Execution `docker-compose.yml:11`; Mekano-API `.env.example:8`) — P-05 / AP-03 — Low — senha de dev `mekano` (ou `mekano_os`) em claro e default de propriedade inclusive em perfil prod (Execution/Registry); credenciais LocalStack `test/test` — sem segredo real, mas remover o default de produção para que a falta de variável falhe a subida.

## Not verified

- Dependências: sem triagem de CVE (sem `mvn dependency-check`/SCA executado) e sem leitura de lockfile/BOM — P-06 apenas por padrões de CI.
- Cache/tempo de vida do JWT no monólito (EdDSA, 15 min, refresh rotativo SHA-256) lido só via reverse; não re-auditado linha a linha.
- Verificação de assinatura do webhook além do trecho `validarAssinatura` (comparação em tempo constante, janela de timestamp) e anti-replay.
- Aplicação de authZ por objeto (IDOR) no monólito: endpoints públicos `GET /os/{id}/status`, `POST /orcamentos/{uuid}/aprovar|reprovar` por UUID — avaliar se UUID não adivinhável basta.
- Logs sem PII/alerta (P-08): não varridos de forma sistemática; reverse sinaliza `recebidoPor` (OS) trafegando no tópico SNS e `erro_mensagem` (Billing) como possível dado sensível.
- Repositórios da fase 3 (Lambda de CPF/JWT, infra K8s, infra de banco): fora de escopo (charter §9). Toda a emissão de token por CPF está lá e não foi auditada.
- Testes, coleção Newman, `scripts/`; IAM/policies completas do Terraform (permissão `sqs:SendMessage` na `os-inbound.fifo` não encontrada para o Execution).

## Observations

- Controles presentes: no monólito, 24 `@RolesAllowed` ativos e 7 `@PermitAll` (por perfil admin/atendente/mecânico/financeiro); consultas parametrizadas (nenhuma concatenação SQL em `createQuery/createNativeQuery`); sem MD5/SHA-1/`Math.random` em código de produção nos 6 repos; segredos reais ausentes do repositório (tokens do Mercado Pago, RDS e GHCR vêm de GitHub Secrets/Secrets Manager); idempotência por `processed_events` e outbox transacional nos serviços de mensageria; RDS privado e criptografado; IRSA com `GetSecretValue` apenas.
- Divergência de postura monólito x microsserviços: o monólito aplica autorização e os cinco microsserviços não (comentada em OS/Registry/Supplies, ausente em Billing/Execution). A autenticação serviço a serviço não existe em nenhum serviço.
- Dependência cruzada: reativar roles na OS quebra hoje o Execution (viraria 503) até existir token de serviço; a ordem de correção sugerida é token de serviço, depois roles.
- Sem conflito com `specs/SECURITY.md` (ainda não gerado). Sem cruzamento com COMPLIANCE.md (LGPD fora do escopo por decisão do operador); a PII sinalizada (Registry: nome, CPF, e-mail, telefone, endereço) serve apenas de contexto para a severidade do finding 4.
- Esta skill classifica, não emite veredito; bloquear ou não é decisão do gm-dev-reviewer / operador.
