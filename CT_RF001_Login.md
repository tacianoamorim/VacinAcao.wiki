## RF001 – Login

### CT001: Realizar login - Usuário e senha válidas.


|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** Deve ser possível ao usuário realizar o login no sistema.

**Pré-Condições:** 
* O usuário deve ter permissão para acessar o sistema.

**Pós- Condições:**
* O sistema deverá exibir a tela de dashboard do sistema.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher os campos login e senha com dados válidos e clica no botão [Logar] |O sistema deverá exibir a tela de dashboard do sistema |


***

### CT002: Realizar login - Usuário com permissão com senha inválida

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema não deve permitir o login de usuário válido utilizando uma senha inválida.

**Pré-Condições:** 
* O usuário deve ter permissão para acessar o sistema.

**Pós- Condições:**
* O sistema deverá exibir a mensagem "Usuário e/ou senha inválidos".

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher o campo login com um código que tenha permissão de acesso, no campo senha informar uma senha diferente da cadastrada e clica no botão [Logar] | O sistema deverá exibir a mensagem "Usuário e/ou senha inválidos" |

***

### CT003: Realizar login - Usuário sem permissão com senha válida

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema não deve permitir o login de usuário sem permissão utilizando uma senha inválida.

**Pré-Condições:** 
* O usuário não deve ter permissão para acessar o sistema.

**Pós- Condições:**
* O sistema deverá exibir a mensagem "Usuário e/ou senha inválidos".

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher o campo login com um código que não tenha permissão de acesso, no campo senha informar uma senha qualquer e clica no botão [Logar] | O sistema deverá exibir a mensagem "Usuário e/ou senha inválidos" |

