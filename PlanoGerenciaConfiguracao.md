## 1. INTRODUÇÃO 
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
| [Código](https://github.com/tacianoamorim/VacinAcao)      | GitHub/VacinAcao/2-CodigoFonte          | Equipe |
| [Documento de Requisitos](https://github.com/tacianoamorim/VacinAcao/wiki/Requisitos)       | GitHub/Wiki          | Equipe |
| [Documento de Casos de Uso](https://github.com/tacianoamorim/VacinAcao/wiki/Casos-de-Uso)      | GitHub/Wiki          | Equipe |
| [Plano de Gerenciamento de Requisitos](https://github.com/tacianoamorim/VacinAcao/wiki/PlanoGerenciaConfiguracao)      | GitHub/Wiki          | Equipe |

### 4.3 Política de para criação de branches
Utilizaremos a seguinte estrutura de branches:

![](https://github.com/tacianoamorim/VacinAcao/blob/master/03-outros/Wiki-imagens/estruturaBranch.png?raw=true)

| nome    | Utilização  |
| ------------- | ------------- |
| master      | Linha estável         |
| developer      | Branch de integração do features        |
| hotfix      | Branch para correção de bug's        |
| release      | Branch criada para geração/teste de versões       |

## 5 PADRÕES
Esta sessão descreve os padrões de identificação dos artefatos adotados para o desenvolvimento do projeto. 

### 5.1 Identificadores
As atas de reunião deve ter a seguinte estrutura: 
T2D-Ata-<DATA>, sendo que, assim como “T2D”, a palavra “Ata” deve ser usada obrigatoriamente. Como identificador de cada ata, utiliza-se a data de realização da reunião referente no formato AAAA-MM-DD. 

### 5.2 Controle de Versão
- As versões dos artefatos sob a gerência de configuração devem ser representadas no padrão “X.Y”, no qual o “X” é um número decimal, que representa uma versão final do artefato, ou seja, cada incremento neste número indica uma aprovação do artefato. Já o “Y” é um número decimal, que representa uma alteração na versão final do artefato, ou seja, cada incremento do mesmo indica uma alteração no artefato.
- As versões dos artefatos relativos as versões do sistema devem ser representadas no padrão “X.Y.Z”, no qual o “X” é um número decimal, que representa uma versão arqutetural, ou seja, cada incremento neste número indica houve uma mudança relevante na arquitetura do projeto. Já o “Y” é um número decimal, que representa uma ou mais novas funcionalidades liberadas e o "Z" é um número decimal, que representa uma ou mais correções de erro liberadas.









#######################################################

## 6 CONTROLE DA CONFIGURAÇÃO  Procedimento de mudança

### 6.1 Procedimento de mudança
Vide Processo de Desenvolvimento da IESolutions.

6.2 Solicitação de mudança (CR)
As solicitações de mudança em requisitos do projeto devem seguir os procedimentos apresentados no Plano de Gerenciamento de Requisitos (IES-PLANO_GERENCIAMENTO_REQUISITOS).
O controle das mudanças realizadas nos artefatos deve ser realizado através da sessão “Histórico de Revisões”, apresentada em cada artefato. Esse histórico deve conter o nome do autor da mudança, a descrição da mesma e sua data de realização. 
Todas as alterações realizadas na baseline devem ser registradas através da ferramenta de issues do Google Code, e, apenas, por membros da fábrica. Cada CR (issue) contém os seguintes campos1: 
Nome 
Descrição
Template
Deve ser escolhida a opção “Mudanca Baseline”.
Summary
Breve descrição do problema.
Description
Descrição detalhada do problema, respondendo as perguntas: 
“Passos para reprodução”, “Qual saída esperada e qual é a saída real?”
E qualquer outra informação que o solicitante achar importante.
Status
Detalhado na sessão a seguir: “Ciclo de vida da CR”.
Owner
Responsável pela resolução da CR.
CC
Co-responsável pela CR.
Labels
Esse campo refere-se ao tipo de CR e a sua prioridade.
Os tipos de CR são:
    Defeito - CR de defeito; 
    Melhoria - CR de melhoria.
E as prioridades, de acordo com as descrições apresentadas na sessão Atributos do documento IES-PLANO_GERENCIAMENTO_REQUISITOS, são:
    Essencial;
    Importante; 
    Desejável.


6.3 Ciclo de vida da CR
Durante o ciclo de vida da solicitação, a CR recebe os seguintes status:

Nome 
Descrição
Nova
CR criada e ainda não atribuída.
Atribuída
CR com um responsável já designado.
Iniciada
CR após atribuída teve seu desenvolvimento iniciado.
Resolvida
Uma CR já definida como resolvida.
Verificada
Mudanças validadas pelo responsável pela abertura da CR.





O fluxo entre as fases pode ser visto na figura a seguir:








Figura 2: Fluxo do Status da Solicitação.

7 AUDITORIA DA CONFIGURAÇÃO

7.1 Auditoria Física
As auditorias físicas visam verificar a adequação da nomenclatura e versionamento dos itens de configuração. Elas devem ocorrer antes de cada Avaliação Independente. Suas não conformidades devem ser corrigidas pelo gerente de configuração.


7.2 Auditoria Funcional
As auditorias funcionais serão realizadas antes da criação de baselines visando garantir que a mesma está sendo criada a partir de um produto estável. Para isso deve-se verificar se o sistema atende aos critérios de aceitação definidos em IES-PLANO_DE_TESTES.

