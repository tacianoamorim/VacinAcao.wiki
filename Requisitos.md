***
# Módulos de Sistema
***
_**MMS ->** Módulo Ministério da Saúde_ 

_**MSS ->** Módulo Secretaria de Saúde_

_**MUS ->** Módulo Unidade de Saúde_  

 _**MU  ->** Módulo Usuário_

***
# Requisitos Funcionais
***
### [RF001] Login
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível realizar o login na aplicação pelos usuários ou demais perfis.
**[MMS],[MSS],[MUS],[MU]**

### [RF002] Cadastro das Campanhas de Vacinação
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

Deve ser possível realizar o cadastro das campanhas de vacinação. Sendo registrados também as informações relativas aos valores utilizados para divulgação e logística. Assim como, o registro da quantidade de vacinas necessárias. 
**[MMS]**

### [RF003] Cadastro de lotes de vacinas
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível realizar o cadastro dos lotes das vacinas pelo administrador do sistema. 
**[MMS]**

### [RF004] Registrar aplicação de vacinas
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível registrar as vacinas aplicadas no sistema. Onde a baixa no estoque deve ser realizada imediatamente após o registro.
**[MUS]**

### [RF005] Registrar distribuição de vacinas
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível realizar o cadastro dos lotes das vacinas pelo administrador do sistema. 
**[MMS]**

### [RF006] Registrar realocação de vacinas
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível registrar os lotes de vacinas adquiridas. 
**[MMS]**

### [RF007] Registrar surto
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

Deve ser possível registrar os surtos identificados no estado. 
**[MSS]**


### [RF008] Registrar fases do desenvolvimento infantil
_**Prioridade:** []Essencial [X]Importante [ ] Desejável_

Deve ser possível Registrar informações inerentes ao desenvolvimento infantil. 
**[MU]**

### [RF009] Registrar sugestões e reclamações
_**Prioridade:** []Essencial [X]Importante [ ] Desejável_

Deve ser possível registrar sugestões ou reclamações a respeitos do app ou a iteração com as unidades de atendimento. 
**[MU]**

### [RF010] Registrar alertas
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

Deve ser possível registrar lembretes para campanhas ou períodos de vacinação inerente a faixa etária.
**[MU]**

### [RF011] Consultar calendário de vacinação
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível consultar a caderneta de vacinação, onde serão exibidos todas as vacinas tomadas com suas informações complementares e as que ainda devem ser tomadas.
**[MU]**

### [RF012] Consultar de disponibilidade de vacinas
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

Deve ser possível consultar em quais unidades de saúde existem vacinas disponíveis para o usuário. 
**[MSS],[MUS],[MU]**

### [RF013] Consultar campanhas disponíveis
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

Deve ser possível consultar campanhas de vacinação previamente cadastradas pelos administradores do sistema. 
**[MMS],[MSS],[MUS],[MU]**


### [RF014] Relatório sobre estoque
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Deve ser possível gerar relatórios referentes ao estoque de vacinas registradas no sistema. 
**[MMS],[MSS],[MUS],[MU]**

### [RF015] Exportar/compartilhar carteira de vacinação
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

O sistema deve permitir que o usuário exporte e\ou compartilhe sua carteira de vacinação.
**[MU]**

***
# Requisitos Não-Funcionais
***
### [RNF01] Performance
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

A resposta que o sistema dá, não pode passar de três segundos com o banco.

### [RNF02] Segurança
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

Qualquer acesso ao sistema será previamente realizado o login.

### [RNF03] Usabilidade
_**Prioridade:** [ ]Essencial [X]Importante [ ] Desejável_

A resposta que o sistema dá, não pode passar de três segundos com o banco.
Interface deve ser simples e intuitivo para que o usuário tenha um bom uso do sistema.

### [RNF04] Registro offline das vacinas
_**Prioridade:** [X]Essencial [ ]Importante [ ] Desejável_

O Sistema deve permitir que o registros das aplicações das vacinas possam ser realizados offline. Desta forma, após o retorno do sistema principal ou da rede de acesso será realizado a sincronização dos dados com o servidor. 

