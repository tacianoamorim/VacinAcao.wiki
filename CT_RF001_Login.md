## RF001 – Login

### CT001: Realizar login com sucesso.

**Tipo de Teste:** Funcional  

**Tipo de Execução:** Manual

**Cenário:** Ambiente do usuário.

**Severidade:** Alta.

**Objetivo:** Deve ser possível ao cliente mover valores entre contas cadastradas no Sistema.
Pré-Condições: 
* O Engenheiro de Teste deve estar logado no sistema.
* A conta destino já estar cadastrada.

**Pós- Condições:**
* O sistema deverá atualizar o saldo e disponibilizar um comprovante de transferência.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário acessa a opção transferência no Menu       |O sistema exibe uma tela para selecionar, cadastrar uma conta destino ou visualizar operações futuras. |
|O usuário seleciona a conta destino.|O sistema exibe uma tela com um formulário para preenchimento do valor e data. |
|O usuário preenche e envia o formulário com o valor e data para realização da transferência. |O sistema exibe a tela com a confirmação de transferência incluída na fila. |


