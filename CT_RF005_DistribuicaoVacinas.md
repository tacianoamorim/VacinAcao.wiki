## RF005 – Distribuição de vacinas

### CT001: Realizar distribuição - Informações válidas


|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** Deve ser possível ao usuário realizar distribuição de lote de vacinas.

**Pré-Condições:** 
* O tester deve estar logado no sistema.
* Deve haver lotes de vacina previamente cadastrados no sistema.

**Pós-Condições:**
* O sistema irá salvar a distribuição do lote.

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O tester deve preencher os campos: região*, endereço*, administração*, tipo da unidade* e complemento| |
|O tester deve apertar em "registrar"| O sistema deverá exibir uma mensagem informando que a distribuição foi salva com sucesso|


***

### CT002: Realizar distribuição - Campo vazio.

|**Tipo de Teste: Funcional**  | **Tipo de Execução: Manual** |
|:--------- | --------- |
|**Cenário: Ambiente do usuário** |**Severidade: Alta** |

**Objetivo:** O sistema não deve permitir que a distribuição de vacinas seja realizada com campos inválidos.

**Pré-Condições:** 
* O usuário deve estar logado no sistema.
* Deve haver lotes de vacina previamente cadastrados no sistema.

**Pós-Condições:**
* O sistema deverá exibir a mensagem informando qual/quais campo(s) não foi/foram preenchido(s).

|Procedimento  |Resultado Esperado |
| :------------ | :----------- |
|O usuário não deve preencher um ou mais campos obrigatórios e apertar em "registrar" | O sistema deverá exibir a mensagem "Campo(s) obrigatório(s) não preenchido(s)" |

