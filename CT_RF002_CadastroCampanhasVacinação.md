## RF002 – Cadastro de vacina

### CT001: Realizar cadastro de campanhas - Cadastro de campanha com sucesso


|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Média** |

**Objetivo:** Deve ser possível ao usuário realizar o cadastro de campanhas.

**Pré-Condições:** 
* O tester deve estar logado no sistema.

**Pós-Condições:**
* O sistema irá salvar o cadastro da campanha.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O tester deve navegar até a aba de cadastro de campanhas| O sistema exibe a tela de cadastro |
|O tester deve preencher os campos: nome*, valor*, código*, data de início da divulgação*, data final da divulgação*, data início execução*, data fim execução*, observação e aperta em "Registrar"|O sistema deverá exibir uma mensagem informando que a vacina foi salva com sucesso|
|O sistema salva os dados e atualiza o banco de dados|


***

### CT002: Realizar cadastro de campanha - Campo vazio.

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Média** |

**Objetivo:** O sistema não deve permitir que o cadastro de campanha seja realizado com campos obrigatórios vazios.

**Pré-Condições:** 
* O tester deve estar logado no sistema.

**Pós-Condições:**
* O sistema deverá exibir a mensagem informando que não foi possível realizar o cadastro da campanha.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O tester deve navegar até a aba de cadastro de campanhas| O sistema exibe a tela de cadastro de campanhas|
|O tester deve preencher os campos: valor*, código*, data de início da divulgação*, data final da divulgação*, data início execução*, data fim execução*, observação e deve manter o campo nome* vazio e apertar em "Registrar"|O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da campanha e informar que existem campos vazios e permanece na aba de cadastro de campanhas|
|O tester deve preencher os campos: nome*, código*, data de início da divulgação*, data final da divulgação*, data início execução*, data fim execução*, observação e deve manter o campo valor* vazio e apertar em "Registrar"|O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da campanha e informar que existem campos vazios e permanece na aba de cadastro de campanhas|
|O tester deve preencher os campos: nome*, valor*, data de início da divulgação*, data final da divulgação*, data início execução*, data fim execução*, observação e deve manter o campo código* vazio e apertar em "Registrar"|O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da campanha e informar que existem campos vazios e permanece na aba de cadastro de campanhas|
|O tester deve preencher os campos: nome*, valor*, código*, data final da divulgação*, data início execução*, data fim execução*, observação e deve manter o campo data de início da divulgação* vazio e apertar em "Registrar"|O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da campanha e informar que existem campos vazios e permanece na aba de cadastro de campanhas|
|O tester deve preencher os campos: nome*, valor*, código*, data inicio da divulgação*, data início execução*, data fim execução*, observação e deve manter o campo data final da divulgação* vazio e apertar em "Registrar"|O sistema deverá exibir uma mensagem informando que não foi possível realizar o cadastro da campanha e informar que existem campos vazios e permanece na aba de cadastro de campanhas|
