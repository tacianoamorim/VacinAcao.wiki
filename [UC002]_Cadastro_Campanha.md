## Pré-condições: 

- O usuário deve estar logado na aplicação como administrador do sistema.


## Pós-condições: 
- Uma nova campanha será cadastrada no sistema.

## Requisitos atendidos: 

[[RF001]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf001-login)
[[RF002]](https://github.com/tacianoamorim/cadegotinha/wiki/Requisitos#rf002-cadastro-das-campanhas-de-vacinação)


## Fluxo de eventos principal

1. O usuário deve preencher as informações ( Nome da campanha*, Público alvo*, Valor disponibilizado para propaganda (TV, Rádio, Web), Valor disponibilizado para os custos logísticos, Quantidade de vacinas disponibilizadas*, Período da campanha* e perído da vacinação* ). **[FE01]**
2. O usuário clica no botão Salvar ou tecla ENTER


## Fluxos Alternativos

**[FA01] Fluxo Alternativo XX**

<Use este espaço para descrever o fluxo alterantivo XXX do caso de uso.>
...

##  Fluxos de Exceção

**[FE01] Campos obrigatórios não preenchidos**

1. Caso algum dos campos obrigatórios não esteja preenchido o sistema deve exibir a mensagem _"Preencha todos os campos obrigatórios"_;
2. O sistema deve destacar todos os campos obrigatórios não preenchidos;
3. O sistema volta para o passo 1 do fluxo principal.
