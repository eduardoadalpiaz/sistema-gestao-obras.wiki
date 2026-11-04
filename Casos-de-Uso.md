# Casos de Uso

## Atores

| Ator | O que faz |
|---|---|
| Administrativo | Gestão completa: obras, gastos, documentos, usuários |
| Engenheiro | Gerencia obras e etapas, acompanha custos |
| Mestre de Obras | No canteiro: **só atualiza o andamento** (`progress`) das etapas |
| Visualizador | Somente leitura |
| TI | Administra usuários e o sistema |
| Dono | Visão executiva: painel e relatórios |

## Diagrama

```mermaid
flowchart LR
  ADM([Administrativo]) --- UC1
  ENG([Engenheiro]) --- UC1
  MES([Mestre de Obras]) --- UC3
  VIS([Visualizador]) --- UC5
  DON([Dono]) --- UC5
  DON --- UC6
  TI([TI]) --- UC7
  ADM --- UC7
  subgraph Sistema
    UC0[Entrar no sistema]
    UC1[Gerenciar obras e etapas]
    UC2[Registrar gastos e comprovantes]
    UC3[Atualizar andamento da etapa]
    UC4[Gerenciar documentos e validade]
    UC5[Consultar painel e obras]
    UC6[Gerar relatórios PDF/Excel]
    UC7[Gerenciar usuários]
  end
  ADM --- UC2
  ADM --- UC4
  ENG --- UC2
  ENG --- UC4
```

## Histórias de usuário

1. **Como Engenheiro**, quero cadastrar uma obra com CEP e área para que o endereço seja preenchido sozinho e o prazo estimado calculado.
2. **Como Mestre de Obras**, quero informar o percentual concluído de cada etapa para que a gerência veja o andamento real sem eu mexer em outros dados.
3. **Como Administrativo**, quero registrar um gasto com o comprovante para comparar o custo realizado com o estimado.
4. **Como Administrativo**, quero ver quais documentos estão vencendo em 30 dias para renovar a tempo.
5. **Como Dono**, quero um painel e relatórios em PDF/Excel para decidir sem abrir cada obra.
6. **Como TI**, quero criar, editar e desativar usuários e perfis para controlar quem acessa.
7. **Como qualquer usuário**, quero ver mudanças de outras pessoas em tempo real para não trabalhar com dados desatualizados.
8. **Como Administrativo**, quero consultar o histórico de auditoria para saber quem alterou um registro.
