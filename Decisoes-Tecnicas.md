# Decisões Técnicas

| Decisão | Escolha | Motivo | Alternativa descartada |
|---|---|---|---|
| Hospedagem | VM Azure + Docker Compose | Controle total, requisito do portfólio, sem plataformas proibidas | Vercel/Railway/Render |
| Proxy/HTTPS | Caddy | Certificado automático com 3 linhas de configuração | Nginx + certbot |
| Banco | PostgreSQL 16 | Relacional, transacional, exigido (sem SQLite) | SQLite, Firebase |
| Tempo real | SSE | Fluxo servidor→cliente é suficiente; simples, funciona sobre HTTP | WebSocket |
| Autenticação | JWT + usuário relido no banco | Sem estado de sessão, mas com revogação imediata | Sessão em memória |
| Acesso a dados | `repo.js` genérico com whitelist | Menos código repetido, evita SQL injection | ORM |
| Estado no front | Context API | Escopo pequeno, sem dependência extra | Redux |
| Deploy | Actions → SSH → compose | Simples e auditável; só com CI verde | Registro de imagens + orquestrador |
| Testes do back | node:test + banco real | Pega erros que mocks escondem | Mocks do banco |
| Relatórios | jsPDF e xlsx no navegador | Sem carga no servidor | Geração no servidor |
| IA | Gemini pelo servidor | Chave protegida, limites controlados | Chamada direta do navegador |
| Observabilidade | Prometheus + Grafana na própria VM | Gratuito, padrão de mercado, dados ficam sob controle do projeto | Serviço de monitoramento pago (SaaS) |
| Métricas | `/metrics` só na rede interna | Evita expor dados do servidor; o Caddy responde 404 por fora | Métricas públicas |
| Análise estática | SonarQube Cloud (plano gratuito) | Integra ao GitHub e ao pull request, com Quality Gate | Análise só local |
| Caddy | Usuário comum com permissão para portas 80/443 | Reduz o impacto de uma invasão no contêiner | Rodar como root |
| Processo | TDD nas mudanças de comportamento, merge com merge commit | O histórico mostra o commit vermelho e o verde | Squash (apagaria a evidência) |
| Dados da sessão | `localStorage` (risco aceito) | Simples para a SPA, o token já fica ali | Cookie `httpOnly` (melhoria futura) |

## Trade-offs conhecidos

- Uma única VM: sem alta disponibilidade (aceitável para o escopo).
- Backup diário automático com cópia no Azure Blob Storage; a restauração em produção continua manual.
- Observabilidade sem alertas automáticos: o painel precisa ser consultado.
- Estado do front concentrado em um contexto grande (1159 linhas), a refatorar.
- Deploy reconstrói na própria VM (curta indisponibilidade).
