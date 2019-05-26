## Pré-condições: 

* A(s) vacina(s) a ser(em) aplicada(s) deve(m) estar cadastrada(s) e disponível(is) no sistema. 
* O usuário deve estar logado como administrador.

## Pós-condições: 

* A(s) vacina(s) é/são registrada(s) na caderneta de vacinação do paciente.

## Requisitos atendidos: 
[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RF004]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf004-registrar-aplica%C3%A7%C3%A3o-de-vacinas)

## Fluxo de eventos principal

1. O usuário entra na aba de registro de vacinas. 
2. O usuário seleciona a vacina a ser aplicada no paciente. 
3. O usuário preenche os dados referentes ao paciente que irá receber a vacina (Número do sus*) e aperta em "Registrar". [FE01] [FA01] [FA02]
3. O sistema salva as informações na caderneta de vacinação e atualiza o banco de dados.

## Fluxos Alternativos

**[FA01] Campo não preenchido**

1. O sistema envia ao usuário uma mensagem informando qual campo obrigatório não foi preenchido e retorna ao passo 3.

**[FA02] Campo com caracteres inválidos**

1. O sistema envia ao usuário uma mensagem informando qual campo obrigatório foi preenchido de forma incorreta e retorna ao passo 3.


##  Fluxos de Exceção

[**FE01] Vacina já aplicada **

1. O sistema envia ao usuário uma mensagem informando que a vacina já foi aplicada e retorna ao passo 1.