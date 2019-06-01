## Pré-condições: 

O usuário deve estar logado no sistema.


## Pós-condições: 

O usuário registra as fases do desenvolvimento da criança.

[[RF008]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf008-registrar-fases-do-desenvolvimento-infantil)

## Fluxo de eventos principal

1. O usuário navega até a aba de registro de fases do desenvolvimento infantil.
2. O usuário preenche os dados referentes a criança. (idade*, peso*, altura*, e outras informações que achar pertinente)
3. O usuário aperta em "registrar" e o banco de dados salva todos os dados no sistema. [FA01] [FA02]
...

## Fluxos Alternativos

[FA01] Campo não preenchido  

O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) não foi/foram preenchido(s) e retorna ao passo 2.

[FA02] Campo com caracteres inválidos  

O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) foi/foram preenchido(s) de forma incorreta e retorna ao passo 2.

##  Fluxos de Exceção

[**FE01] Fluxo de Exceção WW**

<Use este espaço para descrever o fluxo de exceção WW do caso de uso.>