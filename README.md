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
