# litellm-observability-lab

Lab de observabilidade do LiteLLM sobre MicroK8s (ROG/megazord-g16). Reproduz a stack que
vira desenho de EKS em produção: **LiteLLM + Postgres + Redis**, com **Prometheus +
Grafana + Loki** para dashboards e alertas.

## Stack

- **Cluster**: MicroK8s v1.32 (single node), addons `dns`, `hostpath-storage`, `helm3`
- **Gateway**: LiteLLM via Helm chart oficial, com `master_key` em Secret e
  `callbacks: [prometheus]`
- **Dados**: Postgres (StatefulSet) e Redis (rate limit + cache)
- **Métricas**: Prometheus (kube-prometheus-stack) + dashboards oficiais do LiteLLM
- **Logs**: Loki + Grafana Alloy (Promtail está EOL desde 03/2026)
- **Alertas**: PrometheusRule + Alertmanager (webhook; só `team=ai-platform` notifica)

## Fases (cada uma é um commit)

| Fase | Commit | Escopo |
|------|--------|--------|
| 01 | `5f93a94` | Estrutura, plano, `.gitignore`, guarda de segredos |
| 02 | — | Bootstrap do cluster (reset manual do MicroK8s; sem commit dedicado) |
| 03 | `e64a1e2` | Postgres + Redis (StatefulSets, PVCs, Secrets) |
| 04 | `3145914` | LiteLLM via Helm + modelos do Ollama Cloud registrados |
| 05 | `f3e2511` | kube-prometheus-stack + ServiceMonitor (target `up`) |
| 06 | `ba22fcc` → `7f4d891` | Dashboards oficiais LiteLLM + custom "LiteLLM Ops" (4 commits) |
| 07 | `b799bb4`, `deb608c` | Loki + Alloy + correlação `trace_id` |
| 08 | `2a79bf1`, `3f96b90` | Alertas LiteLLM + notificação webhook |

## Regras do repo

- Nenhum segredo no git: `.env*`, `*.key`, `*.pem`, `*.crt` são ignorados; só
  `.env.example` é versionado.
- Chave do Ollama Cloud vive no `.env` do host (mode 600) e entra no cluster como
  Secret via stdin — nunca aparece em YAML, log ou commit.
- Cada commit só entra depois que a fase **subiu e passou no teste de verdade**
  (ex.: fase 04 só quando uma chamada real retorna `usage.total_tokens > 0`).
- GitHub só depois da validação local do Arthur.

## Acesso

```bash
ssh thuurzz@192.168.0.12
microk8s kubectl get nodes -o wide
microk8s helm3 version
```

## Acesso (lab)

| Recurso | URL | Auth |
|---|---|---|
| LiteLLM UI | http://192.168.0.12:30400/ui | usuário `admin`, senha = master key |
| LiteLLM health | http://192.168.0.12:30400/health/readiness | nenhuma |
| Grafana | http://192.168.0.12:30300 | `admin` / senha no Secret `grafana-credentials` |

- A master key vive em `~/litellm-observability-lab/.env` (`LITELLM_MASTER_KEY`).
  Recupere com: `grep MASTER ~/litellm-observability-lab/.env`
- **Login da UI do LiteLLM:** com `UI_PASSWORD` não definido, a UI aceita a *master key
  como senha* (fallback). Para produção, defina `UI_USERNAME`/`UI_PASSWORD` explícitos.
- **`/metrics` autenticado:** o Prometheus raspa com bearer token (Secret
  `prometheus-scrape-token` + `deploy/observability/servicemonitor-litellm.yaml`).
- **Grafana:** senha em `microk8s kubectl -n monitoring get secret grafana-credentials
  -o jsonpath="{.data.admin-password}" | base64 -d`. Nunca no git.
- **Logs (fase 07):** Loki + Alloy no namespace `monitoring`. O LiteLLM roda com
  `json_logs` + `request_correlation_in_logs` ligados, então cada linha carrega
  `trace_id`/`session_id`. No Grafana, o datasource **Loki** aponta direto pro serviço
  `http://loki.monitoring.svc.cluster.local:3100` (o gateway nginx 502a em leitura no
  modo SingleBinary — não usar). Correlação:
  `{namespace="litellm"} |= "<trace_id>"` (Explore → datasource Loki).
- **Alertas (fase 08):** `PrometheusRule` `litellm-alerts` com 4 regras — gateway down
  (`up == 0 or absent(up)`), error rate > 5%, latência p95 > 5s, fila p95 > 1s. O
  Alertmanager roteia **só** alerts com `team=ai-platform` pro webhook; os defaults do
  stack vão pro receiver `null` (descartados). Recebedor de teste: Deployment
  `webhook-receiver` (loga o POST em stdout — veja com
  `microk8s kubectl -n monitoring logs deploy/webhook-receiver`). Troque a URL em
  `deploy/observability/kube-prometheus-stack-values.yaml` quando houver um canal real
  (Slack/Discord/Teams).
- O IP `192.168.0.12` é DHCP — reserve no roteador pra não mudar (e quebrar certs/URLs).

## TODO

- [ ] Seção "rodando no Rancher Desktop" (StorageClass `local-path`, sem `microk8s enable`,
      `helm`/`kubectl` do PATH) — commit futuro, antes de mostrar na empresa.
