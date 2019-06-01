## Pré-condições: 

Deve existir lote de vacinas disponível para distribuição.
Deve existir unidades de saúde cadastradas no sistema.
O usuário deve estar logado como administrador do sistema.


## Pós-condições: 

[[RF005]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf005-registrar-distribui%C3%A7%C3%A3o-de-vacinas)

## Fluxo de eventos principal

1. O usuário seleciona qual unidade irá receber as vacinas.
2. O usuário seleciona qual lote de vacinas será enviado para a unidade e sua quantidade. [FE01]
3. O usuário clica em "registrar" e o sistema salva as informações no banco de dados.


##  Fluxos de Exceção

[FE01] Quantidade insuficiente de vacinas

1. O sistema informa que não há vacinas suficientes para serem enviadas a unidade e retorna ao passo 2.

<Use este espaço para descrever o fluxo de exceção WW do caso de uso.>