# Requisitos

Situação: Feito · Parcial · Futuro

## Funcionais

| ID | Requisito | Situação |
|---|---|---|
| RF01 | Login com e-mail e senha (JWT) | Feito |
| RF02 | Seis perfis: Administrativo, Engenheiro, Mestre de Obras, Visualizador, TI e Dono, com permissões distintas | Feito |
| RF03 | Cadastrar, editar e excluir obras | Feito |
| RF04 | Preencher endereço a partir do CEP (ViaCEP) | Feito |
| RF05 | Exibir a localização da obra no mapa (Google Maps) | Feito |
| RF06 | Cadastrar etapas da obra com andamento (0–100%) | Feito |
| RF07 | Andamento da obra = média do andamento das etapas | Feito |
| RF08 | Situação "No Prazo"/"Atrasada" comparando andamento real e esperado (tolerância de 12 pontos) | Feito |
| RF09 | Estimativa de prazo de conclusão (área, complexidade, pavimentos) | Feito |
| RF10 | Registrar gastos com comprovante anexado | Feito |
| RF11 | Comparar custo estimado × realizado | Feito |
| RF12 | Cadastrar documentos com validade e arquivo | Feito |
| RF13 | Status do documento: válido, vencendo (≤ 30 dias) ou vencido | Feito |
| RF14 | Painel (dashboard) com indicadores e gráficos calculados a partir dos dados reais das obras | Feito |
| RF15 | Relatórios em PDF e Excel | Feito |
| RF16 | Histórico de auditoria (quem fez o quê e quando) | Feito |
| RF17 | Notificações dentro do sistema, incluindo o aviso de documento vencendo em até 30 dias, criado ao entrar no sistema e sem duplicar | Feito |
| RF18 | Notificações por e-mail | Futuro |
| RF19 | Atualização em tempo real entre usuários (SSE) | Feito |
| RF20 | Análise da obra por IA (Gemini) — extra | Feito |
| RF21 | Datas em ordem: o término não pode vir antes do início (obra, etapa e documento), conferido na API e nos formulários | Feito |
| RF22 | Etapa não concluída com o término previsto já vencido aparece como "Atrasada" nos alertas, no relatório de atrasos e no cronograma | Feito |

## Não funcionais

| ID | Requisito | Situação |
|---|---|---|
| RNF01 | Senhas com hash bcrypt | Feito |
| RNF02 | Autenticação por JWT com expiração (sessão 8 h) | Feito |
| RNF03 | Autorização por perfil no servidor, relendo o usuário no banco a cada requisição | Feito |
| RNF04 | SQL parametrizado e lista de colunas permitidas (anti SQL injection) | Feito |
| RNF05 | Limite de requisições e de tentativas de login | Feito |
| RNF06 | Validação de uploads (tipo real, tamanho ≤ 6 MB) | Feito |
| RNF07 | Cabeçalhos de segurança HTTP | Feito |
| RNF08 | Publicado na internet com HTTPS (Azure + Caddy/Let's Encrypt) | Feito |
| RNF09 | Deploy automático após CI verde (GitHub Actions → SSH) | Feito |
| RNF10 | Interface responsiva (celular e desktop) | Feito: telas conferidas em 375 px, 768 px e 1280 px, sem rolagem lateral; no celular o menu vira botão e as listas viram cartões |
| RNF11 | Acessibilidade (WCAG) | Feito: auditoria automática com axe-core nas 9 telas, a cada pull request (botões e filtros com nome acessível); contraste de cor medido com axe-core no Chromium (nível AA, 4,5:1): 0 falhas nas 9 telas, no desktop e no celular, e um teste automático barra as cores abaixo do mínimo (ver [Testes e Qualidade](Testes-e-Qualidade)) |
| RNF12 | Desempenho: compressão HTTP, atualização incremental por SSE e teste de carga | Feito: script `backend/scripts/teste-carga.js`; resultados e limite conhecido em [Testes e Qualidade](Testes-e-Qualidade) |
| RNF13 | Testes automatizados: back ≥ 75%, front ≥ 25% de linhas, exigidos no CI | Feito |
| RNF14 | Backup do banco | Atendido: backup diário (cron 03:00) com cópia no Azure Blob Storage via identidade gerenciada, retenção de 14 dias, restauração testada em banco descartável |
| RNF15 | Observabilidade (métricas e painéis) | Feito: Prometheus + Grafana em produção; `/metrics` não é público (ver [Observabilidade](Observabilidade)) |
| RNF16 | Análise estática de código | Feito: SonarQube Cloud: Security A, Reliability A, Maintainability A (ver [Testes e Qualidade](Testes-e-Qualidade)) |
| RNF17 | Processo de desenvolvimento: TDD nas mudanças de comportamento, CI obrigatório e merge só com checks verdes | Feito |
