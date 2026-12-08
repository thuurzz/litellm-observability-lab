# Classificação de erros do LiteLLM — alertas e incidentes

> **Propósito:** definir, com base em padrões de mercado (ITIL) e na documentação oficial
> do LiteLLM, **quais erros do gateway têm impacto real**, e a partir de **qual quantidade
> (numa janela de tempo)** cada tipo deixa de ser um simples alerta e passa a abrir um
> **incidente** na ferramenta de ITSM.
>
> Este documento é a fonte de verdade para o **time de observabilidade** transformar as
> métricas do dashboard "LiteLLM Ops" em regras de alerta e de abertura automática de
> incidente.

---

## 1. Como o fluxo funciona

1. O LiteLLM expõe métricas em `/metrics` (Prometheus) e logs (Loki) — o dashboard
   "LiteLLM Ops" consome ambos.
2. A partir das métricas, criamos **regras de alerta** no Grafana/Prometheus.
3. Toda regra tem um **limiar de alerta** e um **limiar de incidente** (definidos abaixo).
4. **Alerta** → notificação no **Google Chat** (sem acionar ninguém; é só visibilidade).
5. **Incidente** → abertura **automática de ticket na ferramenta de ITSM** **e** notificação
   no **Google Chat**. Conforme a severidade, aciona plantão (pode acordar gente de madrugada).

> Regra de ouro: **erro de "uso incorreto" do cliente não pode virar incidente.** Se alguém
> chamar um modelo da Google com `max_tokens` maior que o suportado 10 vezes, isso é
> problema do consumidor — vira alerta, não incidente. Incidente é reservado para quando o
> **serviço** (gateway, provedor, infraestrutura) está com problema.

---

## 2. Severidade (padrão ITIL)

Ordem decrescente de gravidade: **SEV-1 é o mais grave**, SEV-5 é o mais leve.

| Severidade | Nome | Impacto | Resposta / acionamento |
|-----------|------|---------|------------------------|
| **SEV-1** | Crítico | Serviço totalmente indisponível, afeta **todos** os usuários | Imediata. Aciona plantão completo + liderança |
| **SEV-2** | Alto | Funcionalidade principal degradada/indisponível para **muitos** usuários | < 30 min. Aciona plantão |
| **SEV-3** | Médio | Impacto parcial, com workaround disponível | < 4 h. Horário comercial |
| **SEV-4** | Baixo | Impacto menor, sem perda de funcionalidade crítica | < 1 dia útil. Sem plantão |
| **SEV-5** | Informativo | Sem impacto real; observação/planejamento | Sem SLA de resposta |

---

## 3. Famílias de erro (agrupamento por responsabilidade)

Classificamos os erros em **5 famílias**, porque "quantidade de erro" só tem significado
quando sabemos **de quem é a responsabilidade**:

| Família | Códigos HTTP | Exception do LiteLLM | Quem é o responsável |
|---------|--------------|----------------------|----------------------|
| **A. Autenticação / autorização** | 401, 403 | `AuthenticationError`, `PermissionDeniedError` | Consumidor (key inválida/expirada) ou possível ataque |
| **B. Validação / uso incorreto** | 400, 404, 413, 422 | `BadRequestError`, `NotFoundError`, `ContextWindowExceededError`, `UnsupportedParamsError`, `UnprocessableEntityError`, `BudgetExceededError` | Consumidor (request malformado, modelo errado, `max_tokens` estourado) |
| **C. Rate limit / quota** | 429 | `RateLimitError` (com `rate_limit_type`) | Gateway (proteção) **ou** provedor (quota esgotada) |
| **D. Timeout / latência** | 408, 504 | `Timeout` | Provedor lento ou rede |
| **E. Upstream / infraestrutura** | 500, 502, 503, 529 | `APIConnectionError`, `ServiceUnavailableError`, `InternalServerError`, `APIError` | Provedor ou o próprio gateway |

> Nota técnica: a métrica `litellm_proxy_failed_requests_metric_total` carrega as labels
> `exception_class` e `exception_status`. **Erros de roteamento HTTP** (ex.: 404 por rota
> inexistente, 405 por método errado) são rejeitados pelo FastAPI *antes* de entrar no
> LiteLLM, então **não** aparecem nessa métrica — só nos logs. Mantenha isso em mente ao
> escrever as queries.

---

## 4. Janelas de avaliação

Usamos **duas janelas** — uma pega **pico** (burst), outra pega **degradação sustentada**:

- **Janela de 5 minutos** → detecção de *burst* (explosão súbita de erros). É o gatilho
  principal de incidente.
- **Janela de 1 hora** → detecção de *tendência* (erros persistentes em volume baixo). É o
  gatilho para incidentes de degradação silenciosa.

> "5 erros" só tem significado se dissermos "em quanto tempo". **Todos os limiares abaixo
> assumem a janela de 5 minutos**, salvo indicação explícita da janela de 1 hora.

---

## 5. Tabela de classificação (a fonte de verdade)

Os números abaixo são **valores iniciais sugeridos** — calibre-os conforme o volume real
de tráfego do ambiente de produção. A coluna "métrica" indica a query base que o time de
observabilidade transforma em regra.

| # | Tipo de erro | Código | Severidade base | Alerta (≥, em 5 min) | Incidente (≥, em 5 min) | Severidade do incidente |
|---|--------------|--------|-----------------|----------------------|-------------------------|-------------------------|
| A1 | Key inválida/expirada (consumidor) | 401 | SEV-5 | 10 | 50 | SEV-3 |
| A2 | Permissão negada (modelo/tool sem acesso) | 403 | SEV-5 | 20 | 100 | SEV-4 |
| B1 | Modelo inexistente | 404 | SEV-5 | 20 | 100 | SEV-4 |
| B2 | Request inválido / parâmetro não suportado | 400 | SEV-5 | 20 | 100 | SEV-4 |
| B3 | `max_tokens`/contexto excedido | 400 | SEV-5 | 20 | — | **não vira incidente** (ver regra 2) |
| B4 | Budget do cliente excedido | 422 | SEV-5 | 10 | — | não vira incidente (é proteção) |
| C1 | Rate limit do **provedor** (quota esgotada) | 429 | SEV-3 | 10 | 30 | SEV-3 |
| C2 | Rate limit do **gateway** (proteção) | 429 | SEV-5 | 20 | 100 | SEV-4 |
| D1 | Timeout do provider | 408 | SEV-3 | 5 | 15 | SEV-3 |
| D2 | Timeout de resposta (gateway 504) | 504 | SEV-3 | 5 | 15 | SEV-3 |
| E1 | Erro de conexão com provedor | 500 | SEV-2 | 5 | 10 | SEV-2 |
| E2 | Provedor indisponível (503) | 503 | SEV-2 | 5 | 10 | SEV-2 |
| E3 | Erro interno não mapeado (5xx) | 500 | SEV-2 | 5 | 10 | SEV-2 |
| E4 | Gateway totalmente fora do ar | — (`up==0`) | SEV-1 | 1 | 1 | **SEV-1** |

**Métricas-base (para o time de observabilidade):**

- Contagem de falhas por tipo: `sum by (exception_class, exception_status)(increase(litellm_proxy_failed_requests_metric_total[5m]))`
- Gateway down: `up{job="litellm"} == 0 or absent(up{job="litellm"})`
- Total de requests (para calcular % quando necessário): `sum(increase(litellm_proxy_total_requests_metric_total[5m]))`

---

## 6. Regras de negócio (as exceções que protegem o plantão)

1. **Erro 4xx de "uso incorreto" não abre incidente.** As famílias A e B são, na esmagadora
   maioria, problema do consumidor. Elas geram **alerta** (visibilidade no Google Chat) e,
   no máximo, um ticket de baixa prioridade no ITSM — **nunca acionam plantão**.

2. **`max_tokens`/contexto excedido (`ContextWindowExceededError`) nunca vira incidente.**
   É o exemplo canônico: um cliente chamando com `max_tokens` acima do limite 10, 20, 100
   vezes é erro dele, não do serviço. Vira alerta, não acorda ninguém.

3. **Rate limit tem duas caras.** Quando o **provedor** está com quota esgotada (impacta
   todos), é incidente SEV-3. Quando é o **gateway** limitando um consumidor (proteção
   funcionando), é alerta SEV-5. A label `rate_limit_type` (ou `category`) diferencia os dois.

4. **Gateway fora do ar é sempre SEV-1.** Não importa a "quantidade" — `up == 0` por 2
   minutos é crítico, porque significa que *ninguém* consegue falar com o serviço.

5. **Degradação sustentada também é incidente.** Mesmo abaixo do limiar de burst, se um tipo
   de erro (famílias C, D ou E) persistir **acima de 10% dos requests totais por 1 hora**,
   abra incidente SEV-3 — é sinal de problema crônico, não de pico pontual.

---

## 7. O que o Grafana faz em cada caso

| Situação | Ação automática |
|----------|-----------------|
| Atingiu o **limiar de alerta** | Notifica no Google Chat. Não abre ticket, não aciona plantão. |
| Atingiu o **limiar de incidente** | Abre ticket na ferramenta de ITSM **e** notifica no Google Chat. Aciona plantão conforme a severidade (SEV-1/2 sim; SEV-3/4 conforme horário). |

---

## 8. Como este documento evolui

- Os limiares da seção 5 são **ponto de partida** — a cada incidente real (ou falso
  positivo), ajuste o número e registre o motivo num commit (mesmo fluxo do resto do repo).
- Qualquer erro novo do LiteLLM (ex.: uma `exception_class` que ainda não mapeamos) deve
  ser adicionado aqui **antes** de virar regra no Grafana.
- A integração ITSM + Google Chat é feita pelo **time de observabilidade**, usando este
  documento como spec — as regras de alerta no Grafana apenas implementam os limiares
  da seção 5.

---

## Referências

- LiteLLM — Exception Types (mapeamento `status_code` → `exception_class`):
  https://docs.litellm.ai/docs/exception_mapping
- LiteLLM — Proxy Error Reference (códigos HTTP e `error.type`):
  https://docs.litellm.ai/docs/proxy/error_reference
- ITIL — gestão de incidentes e severidade (SEV-1 a SEV-5), padrão de mercado.
