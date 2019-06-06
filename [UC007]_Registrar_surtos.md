## Pré-condições: 

O usuário deve estar logado como administrador do sistema.


## Pós-condições: 

O registro do surto de doença é registrado no sistema.

[[RF007]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf007-registrar-surto)

## Fluxo de eventos principal

1. O usuário navega até a aba de registro de surtos.
2. O usuário preenche os dados referentes ao surto da doença. (região*, quantidade aproximada de casos*, tipo de doença*, data*, tipo de surto*, observações) e aperta em "registrar". [FA001] [FA002]
3. O sistema salva os dados no banco de dados.
...

## Fluxos Alternativos

[FA01] Campo não preenchido  

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) não foi/foram preenchido(s) e retorna ao passo 1.

[FA02] Campo com caracteres inválidos  

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) foi/foram preenchido(s) de forma incorreta e retorna ao passo 1.
