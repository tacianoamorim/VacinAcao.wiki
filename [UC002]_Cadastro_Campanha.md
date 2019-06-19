## Pré-condições: 

- O usuário deve estar logado na aplicação como administrador do sistema.


## Pós-condições: 
- Uma nova campanha será cadastrada no sistema.

## Requisitos atendidos: 

[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RF002]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf002-cadastro-das-campanhas-de-vacinação)


## Fluxo de eventos principal

1. O usuário navega até a aba de cadastro de campanha.
2. O usuário deve preencher as informações (nome*, valor*, código*, data de início da divulgação*, data final da divulgação*, data início execução*, data fim execução*, observação). 
3. O usuário clica no botão Salvar. [FA01] [FA02] [FE01]
4. O sistema salva os dados e atualiza o banco de dados.



## Fluxos Alternativos

**[FA01] Campo não preenchido**

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) não foi/foram preenchido(s) e retorna ao passo 2.

**[FA02] Campo com caracteres inválidos**

1. O sistema envia ao usuário uma mensagem informando qual(is) campo(s) obrigatório(s) foi/foram preenchido(s) de forma incorreta e retorna ao passo 2.

## Fluxos Excepcionais 

**[FE01] Campanha já cadastrada**

1. O sistema envia ao usuário uma mensagem informando que a campanha já foi cadastrada e retorna ao passo 2.