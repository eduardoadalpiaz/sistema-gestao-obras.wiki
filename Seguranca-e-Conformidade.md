# Segurança e Conformidade

## Implementado

| Tema | Controle |
|---|---|
| Senhas | bcrypt |
| Sessão | JWT HS256, 8 h; token de verificação de 15 min com `purpose` |
| Autorização | `requireRole` no servidor; usuário relido do banco a cada requisição |
| Injeção SQL | consultas parametrizadas e whitelist de colunas |
| Força bruta | limite geral 300/min por IP; `/auth` 60 por 15 min; login 8 por IP+e-mail; código 5 tentativas |
| Uploads | tipo real (magic bytes) e ≤ 6 MB |
| Transporte | HTTPS automático (Let's Encrypt) |
| Cabeçalhos | HSTS e demais cabeçalhos de segurança (Caddy + app) |
| Segredos | em variáveis de ambiente e GitHub Secrets, fora do Git |
| IA | chave só no servidor; limites por usuário |
| Container do site | Caddy roda como usuário comum (não root), com permissão só para abrir as portas 80/443; site e Caddyfile ficam do root, somente leitura para ele |
| Métricas | `/metrics` não é público (404 pelo Caddy); Prometheus sem porta publicada; Grafana com login e sem acesso anônimo |
| Logs | texto vindo de fora (usuário ou API externa) entra no log sem quebra de linha e com tamanho limitado |
| Cadeia de suprimentos | ações do GitHub fixadas por SHA; `npm ci --ignore-scripts` no CI e nos Dockerfiles |
| Senha padrão | não existe: o primeiro administrador é criado por script, com senha escolhida na hora (mínimo de 12 caracteres) |
| Dados no navegador | só campos conhecidos do usuário (sem senha nem código) vão para o `localStorage` |
| Testes | senha de teste gerada a cada execução; nada de segredo fixo no código ou no CI |
| Verificação | `verificar-producao.sh` confere de fora: rotas protegidas, cabeçalhos, segredos no front e senha padrão (23 verificações, 0 falhas na última execução) |

## OWASP Top 10 (resumo)

Controle de acesso, criptografia, injeção, autenticação e configuração segura estão endereçados pelos itens acima. Componentes vulneráveis dependem de revisão periódica de dependências (`npm audit`).

## LGPD

O sistema guarda dados pessoais mínimos (nome, e-mail, telefone). Há política de privacidade pública (`/privacidade`) e fluxo para exportar, anonimizar ou excluir os dados a pedido do titular, só para o perfil Administrativo. Detalhes em [Privacidade e LGPD](Privacidade-LGPD). Pendência: inventário formal de tratamento.

## Acessibilidade (WCAG)

As 9 telas passam por uma auditoria automática (axe-core) a cada pull request: botões de ícone e filtros têm nome acessível. O contraste de cor foi medido em navegador real (Chromium) nas 9 telas, no desktop e no celular, com 0 falhas no nível AA (4,5:1); um teste automático barra as cores de texto abaixo desse mínimo. Leitor de tela real não foi auditado.

## Licenças

Dependências de código aberto (MIT/ISC/Apache). Falta um arquivo `LICENSE` do projeto e inventário formal.

## Análise estática

SonarQube Cloud: Security A, Reliability A, Maintainability A (ver [Testes e Qualidade](Testes-e-Qualidade)).

## Risco aceito

O usuário logado (sem senha) fica no `localStorage` para manter a sessão após recarregar. O Sonar sinaliza esse armazenamento; ele foi marcado como risco aceito, com justificativa. Melhoria futura: sessão por cookie `httpOnly`.

## Pendências assumidas

Backup automatizado, alertas automáticos de observabilidade, auditoria com leitor de tela real e cookie `httpOnly`.
