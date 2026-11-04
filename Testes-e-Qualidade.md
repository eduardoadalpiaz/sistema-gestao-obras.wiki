# Testes e Qualidade

## Resumo

| Item | Resultado |
|---|---|
| Testes do back-end | 166 (node:test, PostgreSQL real), cobertura de linhas **98%** (mínimo no CI: 75%) |
| Testes do front-end | 109 (Vitest + Testing Library), cobertura de linhas acima de **35%** (mínimo no CI: 25%) |
| Análise estática (SonarQube Cloud) | Security **A**, Reliability **A**, Maintainability **A**; Quality Gate "Sonar way" aprovado |
| Integração contínua | GitHub Actions em todo pull request e push na `main`; deploy só com CI verde |

## Back-end (node:test + PostgreSQL real)

- Os testes sobem a API de verdade e chamam as rotas com um banco PostgreSQL real; o Gemini é simulado.
- Proteção: os testes apagam as tabelas, então se recusam a rodar se o banco não terminar em `_test`.
- A senha de teste é gerada a cada execução (não existe senha fixa no código).
- Cobrem autenticação, perfis, regras de negócio (só `progress` pelo Mestre de Obras, 0–100, média das etapas), uploads, auditoria, notificações, SSE, métricas, validações e cabeçalhos de segurança.
- Há testes que leem os arquivos de configuração e verificam regras de segurança (`politicas-seguranca.test.js`), por exemplo: ações do GitHub fixadas por SHA, `npm ci --ignore-scripts`, sem senha fixa no CI, Caddy sem root.

```bash
cd backend && DATABASE_URL=postgres://postgres:postgres@localhost:5432/obras_test npm run test:coverage
```

## Front-end (Vitest + Testing Library)

- Cobrem cálculos (prazo, status, prazos de documentos), contexto, API, upload, telas principais (login, menu por perfil, histórico) e o formulário de usuários.
- A cobertura do front é menor porque as telas grandes (obras, gastos, documentos, cronograma) têm poucos testes de interface. Isso é uma limitação assumida.

```bash
cd frontend && npm run test:coverage
```

## TDD: ciclos com evidência no GitHub

As mudanças de comportamento seguem o ciclo TDD, cada uma em um pull request com a evidência no GitHub:

1. Branch e **commit vermelho** só com o teste.
2. Pull request aberto, **CI vermelho** (Back-end ✗).
3. **Commit verde** com a implementação, **CI verde**.
4. Merge com merge commit, que preserva o histórico dos dois commits.

A prova está na aba **Actions** (execuções vermelha e verde em sequência) e nos checks de cada pull request.

| Ciclo | O que foi feito em TDD |
|---|---|
| RF17 | Endpoint de avisos de documentos vencendo |
| Vencimentos na tela | O aviso passa a ser pedido automaticamente quando o usuário entra no sistema |
| Vencimentos em uma consulta | A criação dos avisos vira uma única instrução SQL, sem duplicar |
| Painel com dados reais | Os cartões e gráficos do painel passam a ser calculados das obras cadastradas |
| Administrador inicial | Script que cria o primeiro admin sem senha padrão |
| Métricas | Rota `/metrics` com prom-client |
| Observabilidade (configuração) | Testes que leem o Compose, o Caddyfile e o Prometheus e verificam as regras de segurança |
| Usuário no navegador | Só campos conhecidos, sem senha, vão para o `localStorage` |
| Políticas de segurança | Ações fixadas por SHA, `--ignore-scripts`, sem senha fixa, sem `Math.random` |
| Validações puras | E-mail e barras do CORS sem expressão regular, e teclado no histórico |
| CSS e testes | `@import` antes de `@source`, rejeição de promessa sempre com `Error` |
| Log | Texto externo vai ao log sem quebra de linha |
| Caddy sem root | Teste de que o container usa usuário comum, com permissão para as portas 80 e 443 |
| Ambiente de staging | Testes que leem o compose do staging, o Caddyfile e o deploy: banco e segredos separados, sem porta pública, staging antes da produção |
| Documentação | README e guia de contribuição exigidos por teste (links, ambientes, como rodar e testar) |

**Refatorações sem mudança de comportamento** (rótulos de formulário ligados aos campos, `void` em promessas, `Number.parseInt`/`parseFloat`, botões de upload) foram protegidas pelos testes que já existiam, sem teste vermelho próprio.

**Configuração de infraestrutura** não tem como falhar "antes" de existir; ela foi tratada como teste de configuração (arquivos lidos e regras verificadas) mais a conferência em produção.

## Análise estática (SonarQube Cloud)

O repositório é analisado automaticamente a cada pull request e a cada push na `main`, e o resultado aparece como check no GitHub.

| Nota | Antes | Depois |
|---|---|---|
| Security | C (12 issues) | **A** (0 issues) |
| Reliability | C (79 issues) | **A** (7 issues baixas) |
| Maintainability | A | **A** (103 issues abertas, nota A) |

**Principais correções:** segredos de teste fixos removidos, ações do GitHub fixadas por SHA, instalação de dependências sem scripts, `Math.random` trocado por `crypto`, injeção em log, expressões regulares lentas, rótulos de formulário e teclado, promessas sem tratamento e Caddy sem root.

**Risco aceito (1):** o usuário logado (nome, e-mail, perfil, sem senha) é guardado no `localStorage` para manter a sessão após recarregar a página. O Sonar acompanha o dado desde a resposta da API e continua apontando, mesmo com só campos públicos. Justificativa: é o padrão de aplicações React com login pelo navegador, e o token (JWT) já fica no mesmo lugar. A melhoria futura é trocar para cookie `httpOnly`, o que muda a arquitetura de autenticação e fica fora do escopo.

**Cobertura no Sonar:** a cobertura é medida e exigida pelo CI (back 75%, front 25%). Ela não está enviada ao painel do Sonar, por isso o painel mostra cobertura sem dados.

## Integração contínua

Cada pull request roda o back-end (com PostgreSQL de serviço e cobertura mínima), o front-end (testes e build) e o build das imagens Docker. Cobertura abaixo do mínimo reprova o CI, e o deploy só ocorre com CI verde na `main`.

## Limitações assumidas

- Telas grandes do front têm pouca cobertura de interface (cobertura de linhas na faixa de 35% a 40%).
- Não houve testes de carga.
- Cobertura não enviada ao painel do Sonar.
