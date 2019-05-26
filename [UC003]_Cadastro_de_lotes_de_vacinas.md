## Pré-condições: 

* Deve existir lote de vacinas recebido para cadastrar.
* O usuário deve estar logado como administrador no sistema.


## Pós-condições: 

* O lote de vacinas é cadastrado no sistema e registrado no banco de dados.

## Requisitos atendidos: 
[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RF003]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf003-cadastro-de-lotes-de-vacinas)

## Fluxo de eventos principal

1. O usuário navega até a aba de cadastro de lote de vacinas.
2. O usuário preenche os dados referentes ao lote de vacinas. (Data de fabricação*, Data de validade*, Número do lote*, Tipo de vacina*, complemento).
3. O usuário clica em "Registrar". [FA01] [FA02]
4. O sistema salva as informações e atualiza o banco de dados.

## Fluxos Alternativos

**[FA01] Campo não preenchido**

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) não foi/foram preenchido(s) e retorna ao passo 1.

**[FA02] Campo com caracteres inválidos**

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) foi/foram preenchido(s) de forma incorreta e retorna ao passo 1.
