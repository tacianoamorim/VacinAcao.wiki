## RF016 – Cadastro de vacina

### CT001: Realizar cadastro de vacina - Cadastro de vacina com sucesso


|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** Deve ser possível ao usuário realizar o cadastro de vacinas.

**Pré-Condições:** 
* O tester deve estar logado no sistema.

**Pós-Condições:**
* O sistema irá salvar o cadastro da vacina.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O tester deve navegar até a aba de cadastro de vacinas| O sistema exibe a tela de cadastro |
|O tester deve preencher os campos: nome*, código*, prescrição*, lote* e apertar em "Registrar"| O sistema deverá exibir uma mensagem informando que a vacina foi salva com sucesso |
|O sistema salva os dados e atualiza o banco de dados|


***

### CT002: Realizar cadastro de vacina - Campo vazio.

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema não deve permitir que o cadastro de vacinas seja realizado com campos vazios.

**Pré-Condições:** 
* O usuário deve estar logado no sistema.

**Pós-Condições:**
* O sistema deverá exibir a mensagem informando que não foi possível realizar o cadastro da vacina.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O tester deve navegar até a aba de cadastro de vacinas| O sistema exibe a tela de cadastro de vacinas|
|O tester deve preencher os campos:  nome*, código*, prescrição* e manter o campo lote* vazio e aperta em "Registrar| O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da vacina e informar que existem campos vazios e permanece na aba de cadastro.|
|O tester deve preencher os campos:  lote*, código*, prescrição* e manter o campo nome* vazio e aperta em "registrar"| O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da vacina e informar que existem campos vazios e permanece na aba de cadastro.|
|O tester deve preencher os campos:  nome*, lote*, prescrição* e manter o campo código* vazio e aperta em "registrar"| O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da vacina e informar que existem campos vazios e permanece na aba de cadastro.|
|O tester deve preencher os campos:  nome*, código*, lote* e manter o campo prescrição* vazio e aperta em "registrar" |O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da vacina e informar que existem campos vazios e permanece na aba de cadastro.|