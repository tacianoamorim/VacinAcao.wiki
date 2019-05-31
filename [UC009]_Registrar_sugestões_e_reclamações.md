## Pré-condições: 

O usuário deve estar logado como MMS, MSS, MUS ou MU.


## Pós-condições: 

Registrar uma sugestão e/ou reclamação.

[[RF009]](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos#rf009-registrar-sugest%C3%B5es-e-reclama%C3%A7%C3%B5es)

## Fluxo de eventos principal

1. O usuário preenche o campo de assunto da mensagem com o titulo desejado e preenche o campo de mensagem com a reclação e/ou sugestão e envia.
2. O sistema exibe uma mensagem informando que a mensagem foi enviada com sucesso. [FE01]

##  Fluxos de Exceção

[**FE01] Fluxo de Exceção 01 Campos vazios**

1. O sistema destaca os campos vazios e exibe uma mensagem de que não pode haver campos  vazios.