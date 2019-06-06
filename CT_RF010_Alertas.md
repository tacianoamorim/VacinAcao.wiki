## RF010 – Registrar alertas

### CT001: Registrar alertas - Informações válidas


|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** Deve ser possível ao usuário registrar alerta de doenças.

**Pré-Condições:** 
* O usuário deve estar logado no sistema como administrador do sistema.

**Pós-Condições:**
* O registro do alerta de doença é registrado no sistema.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher os campos relacionados ao alerta | O sistema deverá exibir uma mensagem informando que as informações foram salvas com sucesso|


***

### CT002: Registrar alerta - Alerta já cadastrado 

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema não deve permitir que o mesmo registro seja salvo mais de uma vez.

**Pré-Condições:** 
* O usuário deve estar logado no sistema como administrador.

**Pós-Condições:**
* O sistema deverá exibir uma mensagem informando que o alerta já foi registrado.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher os campos iguais ao de um alerta previamente cadastrado e apertar em "registrar" | O sistema deverá exibir a mensagem "Campo(s) obrigatório(s) não preenchido(s)" |

