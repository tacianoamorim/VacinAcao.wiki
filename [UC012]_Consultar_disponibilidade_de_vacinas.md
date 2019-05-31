## Pré-condições: 

O usuário deve estar logado como MMS, MSS, MSU, MU.


## Pós-condições: 

Exibir uma lista com a disponibilidade de vacinas.

[[RF012]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf012-consultar-disponibilidade-de-vacinas)

## Fluxo de eventos principal

1. O usuário clica na opção de consultar a disponibilidade de vacinas.
2. O sistema faz uma consulta ao banco de dados, recebe os dados das vacinas registradas e exibe as vacinas registradas e sua quantidade.[FE01]

##  Fluxos de Exceção

[**FE01] O sistema não conseguiu acessar o banco de dados**

1. O sistema exibe uma mensagem de erro informando que não foi possível acessar o banco de dados.
2. O sistema volta para o passo 1 do fluxo principal.