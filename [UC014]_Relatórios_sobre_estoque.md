## Pré-condições: 

1. O usuário deve estar logado como MUS.
2. O sistema deve ter vacinas previamente cadastradas no sistema.


## Pós-condições: 

O sistema exibe um relatório sobre estoque.

[[RF003]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf003-relat%C3%B3rio-sobre-estoque)

## Fluxo de eventos principal

1. O usuário clica em gerar relatório de estoque.
2. O sistema faz uma consulta ao banco de dados e exibe informações sobre as vacinas cadastradas e suas quantidades em estoque.[FE01]

##  Fluxos de Exceção

[**FE01] O sistema não conseguiu acessar ao banco de dados**

1. O sistema exibe uma mensagem informando que não foi possível conectar ao banco de dados.
2 O sistema volta ao passo 1 do fluxo principal.