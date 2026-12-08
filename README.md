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
- **Alertas**: Alertmanager + regras do Grafana

## Fases (cada uma é um commit)

| Commit | Escopo |
|--------|--------|
| 01 | Estrutura, plano, .gitignore, guarda de segredos |
| 02 | Bootstrap do cluster (script idempotente) |
| 03 | Postgres + Redis (StatefulSets, PVCs, Secrets) |
| 04 | LiteLLM via Helm + modelos do Ollama Cloud registrados |
| 05 | kube-prometheus-stack + ServiceMonitor |
| 06 | Dashboards oficiais LiteLLM + customizados |
| 07 | Loki + Alloy |
| 08 | Regras de alerta + notificação |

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
- O IP `192.168.0.12` é DHCP — reserve no roteador pra não mudar (e quebrar certs/URLs).

## TODO

- [ ] Seção "rodando no Rancher Desktop" (StorageClass `local-path`, sem `microk8s enable`,
      `helm`/`kubectl` do PATH) — commit futuro, antes de mostrar na empresa.
