# Reverse Engineering Report — Mekano / BC Observability (Mekano-infrastructure-Observability)

> **Self-sufficiency:** partial — evidência completa em `reverse/Observability/CANDIDATES.md` (15 RN + 5 PEND candidatas, todas `pending`). Nenhum RN foi criado. Repositório tratado como dado não confiável; leitura estática.

## 1. Architecture Overview & Bounded Contexts
- **Resumo em linguagem de negócio:** é a central de monitoramento do sistema antigo. Um Prometheus lê as métricas do monólito, um Loki guarda os logs que chegam por um agente instalado no cluster, e um Grafana mostra 4 painéis e manda 5 alertas por e-mail. Nada nela conhece os cinco microsserviços.
- **Analysis mode:** `full`. **Layout:** `staged`. **Commit:** `Mekano-infrastructure-Observability @ 7ca89b9` (main). Cruzamentos: `Mekano-Infrastructure-K8s @ 6850983`, `Mekano-OS-Service-API @ b368afb`.
- **Stack:** Terraform (ECS Fargate, ALB, ECR, Cloud Map, SSM, Secrets Manager), imagens próprias de Prometheus, Loki, Grafana e Alloy, GitHub Actions + OIDC (manual).
- **Fluxos:** métricas `monólito /q/metrics → Prometheus → Grafana`; logs `pods → Alloy (EKS) → ALB /loki + Bearer → Alloy gateway (ECS) → Loki → Grafana`.

## 2. Data Model
Sem banco de aplicação. Estado: Prometheus e Loki sem volume persistente (CAND-OBS-005); lock do state do Terraform em S3/DynamoDB (bootstrap).

## 3. Mapped API Contracts
Interfaces: ALB `:3000` (Grafana), `:80` com regra `/loki/*` (push de logs, exige Bearer), SSM `/mekano/<env>/observability/loki-push-url`, Secrets Manager `mekano/observability/alloy-ingest-token`, SSM `/mekano/<env>/gateway/metrics-url` (lido).

## 5. Security (Observed Posture)
Push de logs com Bearer (CAND-OBS-003/004); Grafana público com senha de admin padrão fraca (CAND-OBS-010); alertas com `noDataState: OK` (CAND-OBS-008); e-mail do destinatário dos alertas versionado.

## 7–8. Regras induzidas e PEND
CAND-OBS-001…015 e PEND-OBS-001…005; U-OBS-001…005 (1 evidence-qualified, 4 open).

## 13. Divergências contra os documentos do produto
| # | Documento | O que o documento diz | O que o repositório mostra | Tipo |
|---|---|---|---|---|
| O-01 | RN-056, ADR-011 | Todo microsserviço expõe métricas, logs JSON e correlation id; Prometheus e Grafana são a ferramenta | Stack Prometheus/Grafana existe (ADR-011 confirmado: sem Datadog/New Relic), mas só raspa o monólito; nenhum dos 5 serviços tem alvo | lacuna |
| O-02 | ADR-011 (consequência: Billing ganha métricas) | Serviços replicam logs JSON e correlation id | Sem correlation id em nenhum dashboard/alerta; os painéis usam métricas customizadas do monólito (`os_*`) | lacuna |
| O-03 | RN-048 | Falha definitiva de processamento gera alerta e métrica visíveis | Alerta por log `ERROR` do monólito com `noDataState: OK`; nada sobre DLQ ou serviços | parcial |
| O-04 | ADR-003/ADR-007 (aceites de demo/dados fictícios) | Padrões inseguros de demonstração aceitos | Grafana público + admin padrão: coerente com a aceitação, mas não registrado para esta stack | a decidir |
| O-05 | README interno da stack | Pasta de dashboards "APPLICATION API" | Provisionamento usa "Observability API" | doc interna divergente |

## 14. Contratos entre repositórios
- **Espera do K8s:** agente Alloy que envia logs com `service_name`, e o SSM `gateway/metrics-url`.
- **Oferece ao K8s:** ALB, SSM `loki-push-url` e secret `alloy-ingest-token`.
- **Espera dos serviços (alvo RN-056):** endpoint `/q/metrics` alcançável pelo Prometheus e logs com rótulo de serviço — não verificado nos 5 serviços (U-OBS-003, PEND-OBS-003).
