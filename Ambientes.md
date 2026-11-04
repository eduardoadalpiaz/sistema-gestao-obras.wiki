# Ambientes

O projeto tem três ambientes separados. Cada versão passa pelo staging antes de chegar à produção.

| Ambiente | Onde roda | Banco e segredos | Endereço |
|---|---|---|---|
| **Desenvolvimento** | Computador de quem desenvolve (`docker compose up --build`, ou back e front separados) | Banco local; `.env` local | `localhost` |
| **Staging** | VM da Azure, `docker-compose.staging.yml` | Banco próprio (volume `pgdata_staging`) e segredos próprios (`STAGING_*`) | https://sistema-gestao-obras.northcentralus.cloudapp.azure.com:8443 |
| **Produção** | VM da Azure, `docker-compose.yml` | Banco e segredos de produção | https://sistema-gestao-obras.northcentralus.cloudapp.azure.com |

```mermaid
flowchart LR
  DEV["Desenvolvimento<br/>(computador local)"] -->|pull request + CI verde| MAIN["branch main"]
  MAIN -->|Deploy automático| STG["Staging<br/>:8443"]
  STG -->|/api/health saudável| PRD["Produção<br/>:443"]
```

## Como o staging é isolado

- **Banco próprio:** o staging não toca nos dados da produção. O schema é criado na primeira subida a partir de `backend/sql/schema.sql`.
- **Segredos próprios:** `STAGING_POSTGRES_PASSWORD` e `STAGING_JWT_SECRET` ficam só no `.env` do servidor. Um login da produção não vale no staging.
- **Sem porta pública própria:** os contêineres do staging não publicam portas. Quem recebe a internet na porta 8443 é o Caddy da produção, que encaminha para o site do staging dentro da rede do Docker (`obras-staging-net`) e usa o mesmo certificado HTTPS do domínio.
- **Contêineres:** `db`, `api` e `staging-web` (Caddy simples em HTTP, só na rede interna).

## O que o deploy faz

1. O CI passa na `main`.
2. O workflow Deploy entra na VM, atualiza o código e sobe o staging (`docker compose -f docker-compose.staging.yml up -d --build --wait`).
3. Confere o `/api/health` do staging (precisa responder com o banco conectado).
4. Só então atualiza a produção. Se qualquer passo falhar, o deploy para e a produção continua como estava.

## Primeira configuração do staging (uma vez)

1. No `.env` do servidor, definir `STAGING_POSTGRES_PASSWORD` e `STAGING_JWT_SECRET` (valores aleatórios, diferentes dos de produção).
2. Abrir a porta TCP 8443 no grupo de segurança da VM.
3. Depois do primeiro deploy, criar o administrador do staging uma única vez, com uma senha de 12 ou mais caracteres escolhida na hora (a lógica é a mesma do administrador da produção, em `backend/src/utils/adminInicial.js`).

## Dados

O staging começa vazio e usa dados de teste. Não há cópia de dados reais de produção para ele.
