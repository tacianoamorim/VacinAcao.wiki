## Pré-condições: 

O usuário deve estar logado como administrador do sistema.


## Pós-condições: 

O alerta é registrado no sistema.

[[RF010]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf010-registrar-alertas)

## Fluxo de eventos principal

1. O usuário navega até a aba de registro de alertas.
2. O usuário preenche os dados referentes ao alerta (região*, idade miníma para a vacina*, tipo de vacina*, data que irá ocorrer*, duração*, complemento). 
3. O usuário clica em "registrar" e o sistema salva as informações no banco de dados. [FA01] [FA02] [FE01]


## Fluxos Alternativos

[FA01] Campo não preenchido

O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) não foi/foram preenchido(s) e retorna ao passo 2.

[FA02] Campo com caracteres inválidos

O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) foi/foram preenchido(s) de forma incorreta e retorna ao passo 2.

##  Fluxos de Exceção

[FE01] Alerta já cadastrado

O sistema envia uma mensagem ao usuário informando que ja existe um alerta cadastrado contendo os mesmos dados e retorna ao passo 2.

