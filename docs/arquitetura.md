# Arquitetura do lab

## Fluxo de telemetria

```
LiteLLM ──/metrics──► Prometheus (números) ──► Grafana (dashboards + alertas)
   │                                               ▲
   └── logs (stdout) ──► Alloy ──► Loki ───────────┘
```

Duas trilhas paralelas, um só Grafana:

- **Prometheus** guarda as métricas (token, custo, latência por modelo, erro por
  `exception_class`, budget, rate limit). O LiteLLM só *expõe* `/metrics` — quem guarda
  histórico e desenha é o Prometheus/Grafana.
- **Loki** guarda o texto (stack trace, request_id). É a causa-raiz, não o "quanto".

Correlação entre as duas via `trace_id` (liga `request_correlation_in_logs: true` no
LiteLLM e extrai `trace_id` no Alloy como structured metadata).

## Componentes por fase

- **Postgres**: chaves/teams/spend logs do LiteLLM. No EKS vira RDS; aqui `local-path`.
- **Redis**: rate limiting e response cache do LiteLLM.
- **LiteLLM**: Helm chart, `master_key` + `databaseUrl` em Secret, `callbacks: [prometheus]`.
- **kube-prometheus-stack**: Prometheus + Grafana + Alertmanager. ServiceMonitor do
  LiteLLM já vem no chart (`gateway.metricsServer.enabled`).
- **Loki**: modo Monolithic (até dezenas de GB/dia). Chart OSS agora é
  `grafana-community/loki` (o `grafana/loki` virou Enterprise).
- **Alloy**: substitui o Promtail (EOL 02/03/2026). DaemonSet com `loki.source.kubernetes`.

## Decisões que valem pro EKS

- Métricas na porta **separada** (`4001`) pra isolar scrape de tráfego de inferência.
- Label só de baixa cardinalidade (`namespace`, `container`, `app`); `request_id`,
  `user_id`, `trace_id` vão como **structured metadata**, nunca label.
- `retention_enabled: true` + `delete_request_store` senão o bucket cresce pra sempre
  (no EKS, IAM precisa de `s3:DeleteObject`).
