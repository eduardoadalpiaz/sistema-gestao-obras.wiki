# Deploy

## Ambiente de produção

Uma VM Azure (North Central US) roda cinco contêineres via `docker-compose.yml`:

| Serviço | Imagem | Função |
|---|---|---|
| `db` | postgres:16-alpine | Banco, com volume persistente |
| `api` | Node 22 (Dockerfile do backend) | API Express, porta 3001, healthcheck `/health` |
| `web` | Caddy 2 (Dockerfile do frontend) | Serve o React, HTTPS automático (Let's Encrypt), proxy `/api/*` e `/grafana`; roda como usuário comum |
| `prometheus` | prom/prometheus 2.55.1 | Coleta as métricas da API (rede interna, retenção de 7 dias, sem porta publicada) |
| `grafana` | grafana/grafana 11.3.0 | Painéis, atrás do Caddy em `/grafana`, com login |

## Variáveis de ambiente (arquivo `.env` no servidor, nunca no Git)

`POSTGRES_PASSWORD`, `JWT_SECRET`, `DOMAIN`, `GRAFANA_PASSWORD` (obrigatória: o Compose não sobe sem ela), `GEMINI_API_KEY` (opcional) e, para o staging, `STAGING_POSTGRES_PASSWORD` e `STAGING_JWT_SECRET` (também obrigatórias, e diferentes das de produção). Há um modelo em `.env.producao.example`.

## CI/CD (GitHub Actions)

```mermaid
flowchart LR
  P[git push main] --> CI["CI: testes back + front,<br/>cobertura, build, imagens Docker"]
  CI -->|sucesso| DP["Deploy: SSH na VM"]
  DP --> S["sobe o staging<br/>(docker-compose.staging.yml)"]
  S --> SH["confere /api/health do staging"]
  SH -->|saudável| G["atualiza a produção<br/>(docker compose up -d --build)"]
  G --> H["/api/health"]
  SH -.->|falhou| X["deploy para aqui:<br/>produção intacta"]
```

- `ci.yml`: backend com Postgres de serviço (75% de cobertura mínima), frontend (25%), build das imagens. Roda em todo pull request e em push na `main`.
- `deploy.yml`: dispara só se o CI passar na `main`. Sobe o **staging**, espera ele ficar saudável e confere o `/api/health` dele; só então atualiza a produção (veja [Ambientes](Ambientes)). Usa os segredos `SERVER_HOST`, `SERVER_USER`, `SERVER_SSH_KEY`. As ações do GitHub usadas são fixadas por SHA.
- O deploy é **sempre automático**: não existe publicação manual.

## Primeira instalação

```bash
git clone https://github.com/eduardoadalpiaz/sistema-gestao-obras.git
cd sistema-gestao-obras
# criar .env com as variáveis acima
docker compose up -d --build
```

O sistema **não tem senha padrão**. O primeiro administrador é criado uma única vez pelo script `backend/scripts/criar-admin.js`, com uma senha de 12 ou mais caracteres escolhida na hora (ela não fica em nenhum arquivo do projeto). O script só cria o administrador se o banco ainda não tiver usuários e precisa de acesso ao banco (`DATABASE_URL`), como descrito no `backend/README.md`. A imagem da API não inclui a pasta `scripts/`.

## Caddy sem root: atenção ao volume dos certificados

O contêiner `web` roda como usuário comum (UID 10001). Os certificados HTTPS ficam nos volumes `caddy_data` e `caddy_config`, que precisam pertencer a esse usuário. Em um servidor que já rodava a versão anterior (como root), é preciso acertar o dono **uma vez**, antes de publicar:

```bash
docker compose run --rm --no-deps --user root --entrypoint chown web -R 10001:10001 /data /config
```

Em uma instalação nova, rode o mesmo comando se o Caddy não conseguir gravar em `/data`. Sem a permissão certa, o Caddy não consegue ler os certificados e o site não sobe.

## Backup e restauração

Os scripts ficam em `scripts/` e a pasta `backups/` fica fora do GitHub (tem dados reais).

```bash
# na VM: exporta o banco, comprime e guarda os 14 backups mais novos
./scripts/backup-banco.sh

# no Mac: baixa o backup mais novo da VM
./scripts/baixar-backup.sh

# testa a restauração num banco descartável (não toca no banco de verdade)
./scripts/restaurar-backup.sh backups/obras-AAAAMMDD-HHMMSS.sql.gz
```

### Cópia externa no Azure

Todo dia às 03:00 o cron da VM roda `backup-banco.sh`. Depois de gravar o backup local, o script envia o arquivo para o container privado `backups` da Storage Account `dalpiazobrasbkp` (LRS, mesma região da VM).

- A VM se autentica pela identidade gerenciada, com a função *Storage Blob Data Contributor*. Não há chave de conta, SAS nem senha no servidor.
- Uma regra de ciclo de vida apaga do Azure os backups com mais de 14 dias. Localmente ficam os 14 mais novos.
- Se o envio falhar, o script avisa no log e termina com erro; o backup local continua gravado.

```bash
# na VM: baixa do Azure o backup mais novo (pasta backups/azure)
./scripts/baixar-backup-azure.sh
```

A restauração a partir do Azure foi testada num banco descartável.

A restauração no banco de verdade exige a opção `--producao` e a confirmação digitada `RESTAURAR`. Ela roda numa transação única: se algo falhar, nada fica pela metade.

## Rollback

O código volta pelo próprio pipeline, sem mexer na máquina:

1. Na página do pull request já mesclado, clicar em **Revert**. O GitHub abre um novo pull request que desfaz a mudança.
2. O CI roda nesse pull request. Com o CI verde, fazer o merge.
3. O workflow Deploy publica a versão anterior, passando pelo staging antes da produção.

O banco não volta junto com o código: para recuperar dados, usar o backup acima.

## Verificação

- `https://sistema-gestao-obras.northcentralus.cloudapp.azure.com/api/health` deve responder OK.
- O script `verificar-producao.sh` confere a segurança de fora (rotas protegidas, cabeçalhos, segredos no front):

```bash
./verificar-producao.sh https://sistema-gestao-obras.northcentralus.cloudapp.azure.com https://sistema-gestao-obras.northcentralus.cloudapp.azure.com/api
```

Na última execução: 23 verificações ok, 0 atenção, 0 falhas.
