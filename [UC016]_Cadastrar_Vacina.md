## Pré-condições: 

* O usuário deve estar logado como administrador no sistema.


## Pós-condições: 

* A vacina é cadastrada no sistema e registrada no banco de dados.

## Requisitos atendidos: 
[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RF016]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf016-cadastro-de-vacina)

## Fluxo de eventos principal

1. O usuário navega até a aba de cadastro de vacinas.
2. O usuário preenche os dados referentes a vacina. (nome*, prescrição*).
3. O usuário clica em "Salvar". [FA01]
4. O sistema salva as informações e atualiza o banco de dados.

## Fluxos Alternativos

**[FA01] Campo não preenchido**

1. O sistema exibe a mensagem "Preencha todos os campos" e retorna ao passo 2.


## Diagrama de classe
![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/Diagrama%20de%20classe%20UML%20-%20VACINA.png?raw=true)

## Diagrama de sequência
![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/UML%20VACINA.png?raw=true)
