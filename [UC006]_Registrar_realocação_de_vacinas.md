## Pré-condições: 

Estar logado como MMS ou MUS.


## Pós-condições: 

Registrar no Banco de Dados do Sistema a realocação de vacinas

[[RF006]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf006-registrar-realoca%C3%A7%C3%A3o-de-vacinas)

## Fluxo de eventos principal

1. O usuário seleciona as unidades de saúde que contém as vacinas que serão realocadas e a que receberá, informa a quantidade que será realocada e registra. [FE01]
2. O sistema exibe uma mensagem informando que registrado com sucesso.

##  Fluxos de Exceção

[**FE01] Fluxo de Exceção a unidade que cedeu ficou com estoque vazio**
1. O sistema exibe uma mensagem dizendo que a unidade que cedeu não pode ficar com estoque vazio na realocação.
2. O sistema volta para o passo 1 do fluxo principal.