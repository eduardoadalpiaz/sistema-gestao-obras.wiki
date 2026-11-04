# Sistema de Gestão de Obras

Aplicação web para acompanhar obras de uma incorporadora (Dal Piaz Incorporadora): etapas, andamento, prazos, gastos, documentos e equipe, com perfis de acesso e atualização em tempo real.

- **Produção:** https://sistema-gestao-obras.northcentralus.cloudapp.azure.com
- **Staging:** https://sistema-gestao-obras.northcentralus.cloudapp.azure.com:8443
- **Código:** https://github.com/eduardoadalpiaz/sistema-gestao-obras
- **Autor:** Eduardo Dal Piaz — TCC / Portfólio, Católica SC

## Sumário da Wiki

| Página | Conteúdo |
|---|---|
| [Requisitos](Requisitos) | Requisitos funcionais (RF) e não funcionais (RNF) com situação |
| [Casos de Uso](Casos-de-Uso) | Atores, casos de uso e histórias de usuário |
| [Arquitetura C4](Arquitetura-C4) | Contexto, contêineres e componentes |
| [Fluxos de Negócio](Fluxos-de-Negocio) | Fluxos completos ponta a ponta |
| [Ambientes](Ambientes) | Desenvolvimento, staging e produção |
| [Deploy](Deploy) | Como publicar, CI/CD, backup e rollback |
| [Observabilidade](Observabilidade) | Métricas (Prometheus) e painéis (Grafana) |
| [Testes e Qualidade](Testes-e-Qualidade) | Testes, TDD, análise estática (SonarQube) e CI |
| [Segurança e Conformidade](Seguranca-e-Conformidade) | Controles implementados e pendências |
| [Privacidade e LGPD](Privacidade-LGPD) | Dados pessoais, política e fluxo do pedido do titular |
| [Decisões Técnicas](Decisoes-Tecnicas) | Por que cada tecnologia foi escolhida |

## Stack

React 18 + Vite + TypeScript + Tailwind · Node 22 + Express · PostgreSQL 16 · Docker Compose · Caddy (HTTPS automático) · Prometheus + Grafana · SonarQube Cloud · GitHub Actions · Azure VM.

## Rodar localmente

```bash
# banco + API + site
docker compose up --build
# ou, sem Docker:
cd backend && npm ci && npm start     # precisa de DATABASE_URL e JWT_SECRET
cd frontend && npm ci && npm run dev
```
