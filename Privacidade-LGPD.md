# Privacidade e LGPD

## Dados pessoais tratados

| Dado | Para que serve | Onde fica |
|---|---|---|
| Nome | Identificar quem usa o sistema e quem fez cada alteração | Tabela `usuarios` e histórico de alterações |
| E-mail | Login e contato | Tabela `usuarios` |
| Telefone | Contato (opcional) | Tabela `usuarios` |
| Senha | Autenticação | Só o hash (bcrypt); a senha pura nunca é guardada |

Não há dados sensíveis (art. 5º, II da LGPD). A IA (Gemini) recebe apenas dados da obra, nunca dados pessoais dos usuários.

## Base legal

Execução do contrato de uso do sistema entre a empresa e seus colaboradores (art. 7º, V). A política de privacidade pública informa a finalidade, o controlador e o contato.

## Política de privacidade

Página pública `/privacidade`, sem login, com link na tela de entrada. Informa os dados coletados, a finalidade, o tempo de guarda, os direitos do titular e o contato do controlador. Teste automatizado: `frontend/tests/privacidade.test.tsx`.

## Fluxo do pedido do titular (art. 18)

1. O titular envia o pedido ao contato informado na política de privacidade.
2. Um usuário **Administrativo** confere a identidade de quem pediu.
3. Acesso e cópia dos dados: `GET /users/:id/export` devolve o cadastro e o histórico do usuário, sem hash de senha nem código de verificação.
4. Eliminação ou anonimização:
   - `POST /users/:id/anonymize` troca nome, e-mail e telefone por valores neutros, desativa a conta e invalida a senha. O histórico de alterações é mantido, com o nome "Usuário removido", para preservar a trilha de auditoria (art. 16, II e IV).
   - `DELETE /users/:id` elimina o registro por completo; o histórico fica sem vínculo com o usuário.
5. O administrador responde ao titular com o resultado.

Travas: ninguém anonimiza a si mesmo e o último administrador ativo não pode ser anonimizado. Só o perfil Administrativo acessa essas rotas. Testes: `backend/tests/users.test.js`, bloco "LGPD: dados do titular".

## Transferência internacional

Os dados da obra enviados ao Gemini são processados fora do Brasil (art. 33). Dados pessoais de usuários não fazem parte desse envio.

## Pendências assumidas

Registro formal do inventário de tratamento e canal de atendimento próprio para o titular (hoje, o e-mail de contato).
