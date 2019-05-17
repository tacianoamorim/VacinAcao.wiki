## Pré-condições: 

- O usuário deve ter cadastro no sistema

## Pós-condições: 
- O usuário terá acesso as funcionalidades do sistema referentes ao seu tipo de usuário (administrador ou usuário comum)

<Liste aqui todas as pós-condições do caso de uso. Pós-condição de um caso de uso é a lista de possíveis estados em que o sistema pode estar imediatamente após o término da realização do caso de uso. >
Requisitos atendidos: <Liste aqui todos os requisitos de cliente (RFs, RNFs e RESTs) do qual esse  caso de uso é derivado, referenciando apenas os códigos dos mesmos. Esse campo é obrigatório se a MRT não estiver sendo usada e pelo menos um RF precisa ser referenciado. > 
<Opcional> Casos de Uso relacionados: <Liste aqui todos os casos de uso que possuem dependência com este, referenciando apenas os códigos dos mesmos. > 

[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RF002]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf002-cadastro-das-campanhas-de-vacina%C3%A7%C3%A3o)
[[RF003]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf003-relat%C3%B3rio-sobre-estoque)
[[RF004]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf004-cadastro-de-lotes-de-vacinas)
[[RF005]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf005-consulta-de-calend%C3%A1rio-de-vacina%C3%A7%C3%A3o)
[[RF006]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf006-consulta-de-disponibilidade-de-vacinas)
[[RF007]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf007-consultar-campanhas-dispon%C3%ADveis)
[[RF008]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf008-exportarcompartilhar-carteira-de-vacina%C3%A7%C3%A3o)
[[RNF04]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rnf04-registro-offline-das-vacinas)

[[UC001]](https://github.com/tacianoamorim/VacinAcao/wiki/%5BUC001%5D_Cadastro_Campanha)
## Fluxo de eventos principal

1. O usuário informa o seu login e senha e faz o login

## Fluxos Alternativos

**[FA01] Login ou Senha incorretos 01**

1. O sistema exibe uma mensagem de Login ou senha incorretos.
2. O sistema destaca o campo de Login
3. O sistema volta para o passo 1 do fluxo principal.

##  Fluxos de Exceção

**[FE01] Usuário inexistente 01**
1. O sistema exibe uma mensagem de Usuário inexistente.
2. O sistema volta para o passo 1 do fluxo principal.