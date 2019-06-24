## Pré-condições: 
- O usuário deve ter cadastro no sistema

## Pós-condições: 
- O usuário terá acesso as funcionalidades do sistema referentes ao seu tipo de usuário (administrador ou usuário comum)

## Requisitos atendidos: 
[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RNF02]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rnf02-seguran%C3%A7a)

## Fluxo de eventos principal
1. O usuário informa se o login é de usuário ou servidor.
2. O usuário informa o seu login (matrícula ou número SUS) e senha. [FA01][FA02]
3. O usuário tecla ENTER ou clica no botão OK. 

## Fluxos Alternativos

**[FA01] Login ou Senha incorretos 01**
1. O sistema exibe uma mensagem de "Login ou senha incorreta".
2. O sistema volta para o passo 2 do fluxo principal.

**[FA02] Usuário inexistente**
1. O sistema exibe uma mensagem de usuário ou servidor inexistente.
2. O sistema volta para o passo 2 do fluxo principal.

## Diagrama de classe
![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/[UC001]DiagramaClasse.png?raw=true)

## Diagrama de sequência
![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/[UC001]DiagramaSequencia.png?raw=true)
