# Arquitetura (modelo C4)

## Nível 1 — Contexto

```mermaid
flowchart TB
  U["Usuários da incorporadora<br/>(6 perfis)"]
  S["Sistema de Gestão de Obras<br/>web app"]
  V["ViaCEP<br/>consulta de endereço"]
  M["Google Maps<br/>mapa da obra"]
  G["Google Gemini API<br/>análise por IA"]
  U -->|HTTPS, navegador| S
  S -.->|CEP, do navegador| V
  S -.->|iframe| M
  S -->|prompt, pelo servidor| G
```

## Nível 2 — Contêineres

```mermaid
flowchart TB
  B["Navegador<br/>React SPA"]
  subgraph VM["Azure VM — Docker Compose"]
    W["web — Caddy 2<br/>HTTPS automático, serve o build React,<br/>proxy /api/* e /grafana<br/>roda como usuário comum"]
    A["api — Node 22 + Express<br/>porta 3001, JWT, regras de negócio, SSE"]
    D[("db — PostgreSQL 16<br/>volume persistente")]
    P["prometheus<br/>coleta /metrics a cada 15 s, 7 dias"]
    GR["grafana<br/>painéis, com login"]
  end
  B -->|HTTPS 443| W
  W -->|"/api/* (sem buffer p/ SSE)"| A
  W -->|"/grafana"| GR
  A -->|SQL parametrizado| D
  P -->|"rede interna: api:3001/metrics"| A
  GR -->|consulta| P
  A -->|HTTPS| G["Gemini API"]
```

## Nível 3 — Componentes da API

```mermaid
flowchart LR
  R["Rotas<br/>auth, users, obras, etapas,<br/>gastos, documentos, ia"] --> MW
  MW["Middlewares<br/>rate limit, authenticate,<br/>requireRole, errorHandler,<br/>métricas (prom-client)"]
  R --> REPO["repo.js<br/>CRUD genérico + whitelist<br/>de colunas"]
  REPO --> PG[(PostgreSQL)]
  R --> RT["realtime.js<br/>SSE com debounce 300 ms"]
  R --> UP["Validação de upload<br/>magic bytes, ≤ 6 MB"]
  R --> AUD["Auditoria e notificações"]
  AUD --> PG
```

## Frontend

`construction-context.tsx` concentra o estado e os cálculos de negócio (andamento, prazo, status de documentos). As telas consomem esse contexto; `utils/api.ts` fala com a API e `utils/fileUpload.ts` comprime e converte arquivos. Relatórios usam jsPDF e xlsx no navegador.

## Modelo de dados

Sete tabelas com chave primária UUID: usuários, obras, etapas, gastos, documentos, auditoria e notificações.
