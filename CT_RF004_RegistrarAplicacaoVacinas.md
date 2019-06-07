## RF004 - Registrar aplicação de vacinas

### CT001 - Registro de vacina aplicada com com campos preenchidos corretamente

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema deve efetuar o registro da aplicação da vacina.

**Pré-Condições:** 
* O usuário deve estar logado como administrador.
* A(s) vacina(s) a ser(em) aplicada(s) deve(m) estar cadastrada(s) e disponível(is) no sistema. 

**Pós-Condições:**
* O sistema deverá mostrar uma mensagem de vacina registrada com sucesso.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve selecionar a vacina a ser aplicada preencher os campos obrigatórios referentes ao paciente e clica no botão [registrar] |O sistema deverá registrar no banco de dados e exibir uma mensagem de registro realizado com sucesso na tela |

### CT002 - Campos obrigatórios não preenchidos

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Essencial** |

**Objetivo:** O sistema não deve efetuar o registro com a falta de preenchimento de campos obrigatórios.

**Pré-Condições:** 
* O usuário deve estar logado como administrador.
* A(s) vacina(s) a ser(em) aplicada(s) deve(m) estar cadastrada(s) e disponível(is) no sistema. 

**Pós-Condições:**
* O sistema deverá mostrar uma mensagem de campo(s) obrigatório(s) não preenchido(s) e destacar os campos não preenchidos.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve deixar de preencher os campos obrigatórios e clica no botão [registrar] |O sistema deverá exibir a mensagem de campos obrigatórios não preenchidos e destacar os campos na tela |