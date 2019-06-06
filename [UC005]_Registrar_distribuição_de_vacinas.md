## Pré-condições: 

Deve existir lote de vacinas disponível para distribuição.
O usuário deve estar logado como administrador do sistema.


## Pós-condições: 

[[RF005]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf005-registrar-distribui%C3%A7%C3%A3o-de-vacinas)

## Fluxo de eventos principal

1. O preenche os dados relacionados a unidade que irá receber o lote de vacinas: região*, endereço*, administração*, tipo da unidade*, complemento. [FA01] [FA02]
2. O usuário seleciona qual lote de vacinas será enviado para a unidade e sua quantidade*. [FE01] [FA01] [FA02]
3. O usuário clica em "registrar" e o sistema salva as informações no banco de dados.


##  Fluxos de Exceção

[FE01] Quantidade insuficiente de vacinas

1. O sistema informa que não há vacinas suficientes para serem enviadas a unidade e retorna ao passo 2.

## Fluxos alternativos

[FA01] Campo não preenchido

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) não foi/foram preenchido(s) e retorna ao passo 2.

[FA02] Campo com caracteres inválidos

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) foi/foram preenchido(s) de forma incorreta e retorna ao passo 2.