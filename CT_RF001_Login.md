## RF001 – Login

### CT001: Realizar login com sucesso.

**Tipo de Teste:** Funcional  

**Tipo de Execução:** Manual

**Cenário:** Ambiente do usuário.

**Severidade:** Alta.

**Objetivo:** Deve ser possível ao usuário realizar o login no sistema.

**Pré-Condições:** 
* O usuário deve ter permissão para acessar o sistema.

**Pós- Condições:**
* O sistema deverá exibir a tela de dashboard do sistema.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher os campos login e senha com dados válidos e clica no botão [Logar] |O sistema deverá exibir a tela de dashboard do sistema |


***

### CT002: Realizar login utilizando senha ou usuário inválidos.

**Tipo de Teste:** Funcional  

**Tipo de Execução:** Manual

**Cenário:** Ambiente do usuário.

**Severidade:** Alta.

**Objetivo:** O sistema não deve permitir o login de usuários que informem login ou senha inválidos.

**Pré-Condições:** 
* O usuário não deve ter permissão para acessar o sistema.

**Pós- Condições:**
* O sistema deverá exibir mensagem de erro não permitindo o login.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário deve preencher os campos login e senha e clica no botão [Logar] |O sistema deverá exibir a mensagem de erro "Login ou senha inválida" |



