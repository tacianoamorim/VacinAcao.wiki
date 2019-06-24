## 1. Introdução 
O objetivo deste documento é registrar as decisões pertinentes à gerência de configuração. Deve-se então identificar, manter a integridade e gerenciar os itens de configuração do sistema VacinAção. 

## 2. Processo de gerencia de configuração
A gerência de configuração é feita por meio do Github, utilizando todas as ferramentas disponíveis nele. Cada desenvolvedor irá trabalhar em uma branch específica para a task, partindo inicialmente da branch de desenvolvimento (DEVELOP), onde após finalizada e testada, a solicitação de pull request será feita para a branch de desenvolvimento. Após o final do ciclo de tarefas, será feito um merge com a branch master que já contém todos os incrementos funcionais e devidamente testados.

## 3. Ferramentas  
Ferramentas necessárias para o desenvolvimento das atividades.

| Ferramenta    | Versão        |   Objetivo   |
| ------------- | ------------- | ------------ |
| Github        | 2019          | Gerencia mudanças nos artefatos. |
| Github/Wiki   | 2019          | Criação e atualização dos documentos.  |
| Browser       | Qualquer      | Acesso a ferramenta de controle de mudanças, e site da fábrica. |
| Eclipse       | IDE 2019‑03   | IDE utilizado para desenvolvimento do sistema.  |
| Astah UML     | 2019          | Ferramenta utilizada para modelar os diagramas. |
| EERCASE       | 2019          | Ferramenta utilizada para modelar o EER. |
| Editor de texto | Atual          | Ferramenta utilizada para edição de artefatos,podendo ser o Write(LibreOffice) ou Word(Microsoft). |
| WhatsApp       | Atual          | Ferramenta utilizada para Comunicação. |

## 4. Gerenciamento da configuração 

### 4.1 Armazenamento dos itens de configuração  
O repositório para controle dos itens de configuração gerados no desenvolvimento do projeto segue a estrutura de diretórios a seguir:

![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/estruturaPastas.png?raw=true)

### 4.2 Artefatos dos itens de configuração
Os artefatos que estão sobre controle da gerência de configuração, bem como sua localização no repositório estão relacionados na tabela a seguir:

| Artefato    | Localização        |   Responsável   |
| ------------- | ------------- | ------------ |
| [Plano de Gerenciamento de Requisitos](https://github.com/tacianoamorim/VacinAcao/wiki/PlanoGerenciaConfiguracao)      | GitHub/Wiki          | Equipe |
| [Código](https://github.com/tacianoamorim/VacinAcao)      | GitHub/VacinAcao/2-CodigoFonte          | Equipe |
| [Documento de Requisitos](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos)       | GitHub/Wiki          | Equipe |
| [Documento de Casos de Uso](https://github.com/tacianoamorim/VacinAcao/wiki/Casos-de-Uso)      | GitHub/Wiki          | Equipe |


### 4.3 Política de para criação de branches
Utilizaremos a seguinte estrutura de branches:

![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/estruturaBranch.png?raw=true)

_Ref.: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow_

| Branch    | Utilização  |
| ------------- | ------------- |
| master      | Linha estável         |
| develop      | Branch de integração do features        |
| hotfix/      | Branch para correção de bug's        |
| release/      | Branch criada para geração/teste de versão       |
| feature/      | Branch criada para evolução do sistema       |


## 5 PADRÕES
Esta sessão descreve os padrões de identificação dos artefatos adotados para o desenvolvimento do projeto. 

### 5.1 Identificadores
As atas de reunião deve ter a seguinte estrutura: 
T2D-Ata-<DATA>, sendo que, assim como “T2D”, a palavra “Ata” deve ser usada obrigatoriamente. Como identificador de cada ata, utiliza-se a data de realização da reunião referente no formato AAAA-MM-DD. 

### 5.2 Controle de Versão
- As versões dos artefatos sob a gerência de configuração devem ser representadas no padrão “X.Y”, no qual o “X” é um número decimal, que representa uma versão final do artefato, ou seja, cada incremento neste número indica uma aprovação do artefato. Já o “Y” é um número decimal, que representa uma alteração na versão final do artefato, ou seja, cada incremento do mesmo indica uma alteração no artefato.
- As versões dos artefatos relativos as versões do sistema devem ser representadas no padrão “X.Y.Z”, no qual o “X” é um número decimal, que representa uma versão arquitetural, ou seja, cada incremento neste número indica houve uma mudança relevante na arquitetura do projeto. Já o “Y” é um número decimal, que representa uma ou mais novas funcionalidades liberadas e o "Z" é um número decimal, que representa uma ou mais correções de erro liberadas.


## 6 CONTROLE DA CONFIGURAÇÃO

### 6.1 Solicitação de mudança (CR)
Todas as alterações realizadas na baseline devem ser registradas através da ferramenta de issues do GitHub, e, apenas, por membros da fábrica. Cada CR (issue) contém os seguintes campos: 
- Título 
`descreva o número do caso de uso afetado e um resumo do erro, ex. [UC001] <resumo do erro>. Caso afete mais de um ou nenhum descreva [UC000] <resumo do erro>.`
- Texto
`RESUMO:`
`Breve descrição do problema.`
`DESCRIÇÃO:`
`Descrição detalhada do problema, respondendo as perguntas: `
`“Passos para reprodução”, “Qual saída esperada e qual é a saída real?”`
`E qualquer outra informação que o solicitante achar importante.`
- Deve ser atribuído a issue a algum membro da equipe
- Deve ser aplicado o rótulo new ou bug a issue

![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/templateIssue.png?raw=true)

### 6.2 Quadro de atividades

Todas as atividades serão visualizadas no quadro online 
![Quadro de atividades do projeto](https://github.com/tacianoamorim/VacinAcao/projects/1)

### 6.3 Ciclo de vida da CR
Durante o ciclo de vida da solicitação, a CR recebe os seguintes Rótulos:

|   Estado inicial  |   Próximo estado   | Descrição |
| ------------- | ------------- | ---------------- |
|  - - - -   |   new / bug   | Aplicar a novas issues (apenas na criação e não deve ser removida)|
|  - - - -   |  in progress  | Informa que está em execução |
|  in progress   |  done | Informa que já foi implelemntado |
|  done   | tested  | Informa que está sendo testado |
| tested  | rejected | Informa que foi encontrado inconsistência |
| tested  | Released | Informa que foi aprovado nos testes e está esperando a publicação |
| Released  | published |  Informa que já foi publicado |

