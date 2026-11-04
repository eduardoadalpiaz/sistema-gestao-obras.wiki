# Fluxos de Negócio

## Fluxo 1 — Cadastro e acompanhamento de uma obra

```mermaid
sequenceDiagram
  actor E as Engenheiro
  actor M as Mestre de Obras
  participant S as Sistema
  E->>S: Cria obra (CEP, área, pavimentos, complexidade)
  S-->>E: Endereço via ViaCEP + prazo estimado
  E->>S: Cadastra etapas
  M->>S: Atualiza andamento da etapa (0–100%)
  S->>S: Andamento da obra = média das etapas
  S->>S: Compara real × esperado (tolerância 12)
  S-->>E: Situação "No Prazo" ou "Atrasada"
  S-->>E: Atualização em tempo real (SSE) + auditoria
```

Regras: o Mestre de Obras só pode alterar `progress`; valores fora de 0–100 são rejeitados (HTTP 400).

## Fluxo 2 — Gastos e custo da obra

1. Administrativo abre a obra e registra um gasto (valor, categoria, data).
2. Anexa o comprovante; o servidor valida o tipo real do arquivo e o tamanho (≤ 6 MB).
3. O sistema recalcula custo realizado × estimado e atualiza o painel.
4. A ação fica no histórico de auditoria e os demais usuários veem a mudança em tempo real.

## Fluxo 3 — Documentos e vencimento

1. Cadastro do documento (alvará, ART etc.) com data de validade e arquivo.
2. O status é calculado: **vencido** (data passou), **vencendo** (≤ 30 dias) ou **válido**.
3. Ao entrar no sistema, o servidor cria um aviso (notificação) para cada documento que vence em até 30 dias, uma vez só por documento.
4. O painel destaca vencidos e vencendo; o responsável renova e atualiza a validade.

## Fluxo 4 — Gestão de usuários

1. TI/Administrativo cria o usuário com perfil e senha (guardada com bcrypt).
2. No primeiro acesso há verificação por código (token de 15 min com finalidade própria).
3. Ao editar, a senha é opcional: em branco mantém a atual.
4. Toda requisição relê o usuário no banco, então desativar ou trocar o perfil vale imediatamente.

## Fluxo 5 — Relatório e análise por IA (extra)

O Dono gera PDF/Excel no navegador. A análise por IA é feita pelo servidor (chave só no backend), com limite de 8 por minuto e 60 por dia por usuário.
