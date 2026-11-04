# Observabilidade

O sistema expõe métricas da API, que o Prometheus coleta e o Grafana mostra em um painel. Tudo roda no mesmo `docker-compose.yml`, na VM Azure.

```mermaid
flowchart LR
  API["api<br/>prom-client em /metrics"] -->|"a cada 15 s<br/>(rede interna)"| P["Prometheus<br/>retenção 7 dias"]
  P --> G["Grafana<br/>painel provisionado"]
  U["Navegador"] -->|"HTTPS /grafana<br/>login obrigatório"| W["Caddy"]
  W --> G
  U -. "/api/metrics → 404" .-> W
```

## O que é medido

| Painel | Pergunta que responde |
|---|---|
| Requisições por segundo (por rota) | Quais rotas são mais usadas? |
| Erros 5xx por segundo | A API está falhando? |
| Tempo de resposta p95 (por rota) | Alguma rota está lenta? |
| Requisições por status | Quantas respostas 200, 401, 404...? |
| Memória da API | Há vazamento de memória? |
| CPU da API | A API está sobrecarregada? |

Os identificadores das rotas são trocados por `:id` (por exemplo `/obras/:id`), para não criar uma série de métricas para cada obra; rotas inexistentes aparecem como `desconhecida`.

## Decisões de segurança

- **`/metrics` não é público.** O Prometheus lê direto da API pela rede interna do Docker (`api:3001/metrics`). Pelo endereço público, o Caddy responde **404** para `/api/metrics`.
- **Prometheus sem porta publicada.** Só o Grafana é acessível de fora, e somente por `/grafana`, atrás do Caddy (HTTPS).
- **Grafana com login** (usuário `admin` e senha do `.env`, variável `GRAFANA_PASSWORD`, obrigatória: o Compose recusa subir sem ela). Acesso anônimo desligado.
- Fonte de dados e painel são **provisionados por arquivos** em `observability/`, então um servidor novo já sobe com o painel pronto.

## Arquivos

| Arquivo | Função |
|---|---|
| `backend/src/metrics.js` | Métricas HTTP e do processo (prom-client) e o handler de `/metrics` |
| `observability/prometheus.yml` | O que coletar e de quanto em quanto tempo |
| `observability/grafana/provisioning/` | Fonte de dados (Prometheus) e pasta de painéis |
| `observability/grafana/dashboards/api.json` | O painel com os 6 gráficos |
| `frontend/Caddyfile` | Bloqueio de `/api/metrics` e proxy de `/grafana` |

## Como demonstrar

1. Abra `https://sistema-gestao-obras.northcentralus.cloudapp.azure.com/grafana`, entre com o login e abra o painel "API - Sistema de Gestão de Obras".
2. Use o sistema em outra aba (login, abrir uma obra) e veja as requisições aparecerem nos gráficos em até 15 segundos.
3. Abra `/api/metrics` no navegador: a resposta é 404, porque as métricas não são públicas.

## Testes

A parte de código (`/metrics`) foi feita em TDD (`backend/tests/metricas.test.js`). A parte de configuração (Compose, Caddyfile, Prometheus, Grafana) é protegida por testes que leem os arquivos e verificam as regras de segurança: `/metrics` bloqueado, Prometheus sem porta publicada, senha do Grafana obrigatória, acesso anônimo desligado (`backend/tests/observabilidade-infra.test.js`).

## Limitações assumidas

- Sem alertas automáticos (e-mail ou mensagem) quando algo falha: o painel precisa ser olhado.
- Sem coleta de logs centralizada: os logs ficam nos contêineres (`docker compose logs`).
- Retenção de 7 dias, suficiente para o escopo do projeto.
