## RF007 – Registrar surtos

### CT001: Registrar surtos - Informações válidas


|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** Deve ser possível ao usuário registrar surtos de doenças.

**Pré-Condições:** 
* O usuário deve estar logado no sistema como administrador do sistema.

**Pós-Condições:**
* O registro do surto de doença é registrado no sistema.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher os campos relacionados ao surto |O sistema deverá exibir uma mensagem informando que as informações foram salvas com sucesso|


***

### CT002: Registrar surto - Campo vazio

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema não deve permitir que o registro de surtos seja salvo com campos vazios.

**Pré-Condições:** 
* O usuário deve estar logado no sistema como administrador.

**Pós-Condições:**
* O sistema deverá exibir a mensagem informando qual/quais campo(s) não foi/foram preenchido(s).

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário não deve preencher um ou mais campos obrigatórios e apertar em "registrar" | O sistema deverá exibir a mensagem "Campo(s) obrigatório(s) não preenchido(s)" |

