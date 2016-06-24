# Sprint 1

### 1. Planejamento da Sprint

**1.1 Papéis da Sprint**

Papel | Integrante
----------|----------
Scrum Master | Dandara
Product Owner | Isaac
Updater | Geison
Tracker | Laura
Commiter | Marcos
Desenvolvedor | <ul><li>André</li><li>Naiara</li><li>Leonardo</li><li>Matheus</li><li>Gabriel</li><li>Victor</li></ul>

**1.2 Backlog da Sprint**

Identificador | História | Pontuação | Responsáveis 
------------|------------|------------|------------
US001 | Eu, como usuário, desejo visualizar uma rota para a US mais próxima, para chegar mais rápido a um hospital em caso de emergência | 40 | Leonardo e André, Gabriel e Marcos  
US002 | Eu como usuário desejo manter meu cadastro (ficha médica) para que meus dados estejam sempre atualizados | 13 | Victor e Laura
TS003 | Eu como desenvolvedor desejo testar a funcionalidade “Mostrar Us’s no mapa”, desenvolvida na primeira release, para garantir que a mesma esteja funcionando corretamente e assim ter um produto final de qualidade. | 8 | Naiara e Matheus
TS004 | Eu como desenvolvedor desejo testar a funcionalidade “Exibir Listas de US's”, desenvolvida na primeira release, para garantir que a mesma esteja funcionando corretamente e assim ter um produto final de qualidade.| 8 | Naiara e Matheus


* Pontuação Planejada para a Sprint: **69 pontos**

**Critérios de Aceitação das Histórias de Usuário**

**US** | **Critérios de Aceitação**
------------|------------
**US001** | <ul><li>No mapa devem ser mostrados somente USs da região, excluindo clínicas e outros que não sejam de cunho emergencial</li><li>A rota deve ser feita para a US mais próxima do usuário, excluindo as demais que se encontram na região.</li><li>O Google Maps deve ser aberto com a rota traçada até a US de destino.</li></ul>
**US002.** |<ul><li>Para cadastrar as informações deve ser exibido um formulário  com os campos necessários.</li><li>Após preencher os campos e clicar no botão de salvar, os dados devem ser validados.</li><li>Caso algum campo tenha entrada inválida, os campos em questão devem ser destacados. Caso contrário, os dados serão salvos no banco de dados e uma mensagem de sucesso deve ser emitida ao usuário.</li><li>Para editar as informações, o usuário deve  clicar na opção de editar sua ficha médica e os campos do formulário devem ser exibidos.</li><li>Após editar os campos e clicar no botão de salvar, os dados devem ser validados.</li><li>Caso algum campo tenha entrada inválida, os campos em questão devem ser destacados. Caso contrário, os dados serão salvos no banco de dados e uma mensagem de sucesso deve ser emitida ao usuário.</li><li>Para excluir a ficha médica, o usuário deve clicar na opção de Excluir Ficha Médica.</li><li>O usuário será perguntando se realmente deseja excluir a ficha e confirma mais uma vez</li><li>A ficha médica é excluída do sistema e uma mensagem é emitida ao usuário.</li></ul>
**TS003.** |<ul><li> Devem ser criados testes unitários para todas as classes implementadas para criação dessa funcionalidade.</li><li> A cobertura de testes deve ser de no mínimo 90%. </li><li>Devem ser feitos também os testes de de aceitação automatizados. </li></ul>
**TS004.** |<ul><li> Devem ser criados testes unitários para todas as classes implementadas para criação dessa funcionalidade.</li><li> A cobertura de testes deve ser de no mínimo 90%. </li><li>Devem ser feitos também os testes de de aceitação automatizados. </li></ul>

### 2. Resultados

**Acompanhamento do projeto**

<a href="https://github.com/fga-gpp-mds/2016.1-Emergo/wiki/Backlog-do-Produto"><img src="https://raw.githubusercontent.com/fga-gpp-mds/2016.1-Emergo/a8f81a60b97a9a446a6e9e70107e8c4cf898b4e7/EmerGo/imagens/A-S01.PNG"></a>

*Clique na imagem para acessar o Backlog do Projeto*


**2.1 Burndown**

<a href="https://docs.google.com/spreadsheets/d/1N5r7tyeCPgOZCIBjbfQtPS2ubxr1cSLS6robmHFninM/edit?usp=sharing" > <img src="https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/S01.PNG"> </a>

\* Para maiores informações, clique na imagem.

**2.2 Velocity**

![Velocity1](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/V1.png)

**2.3 EVM**

![EVM1](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/6f7072abfb652491363d4aab438429f464a154ad/EmerGo/imagens/EVM1.png)

![Siglas](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/SiglasEVM.png)

### 3. Quadros

**3.1 Pareamento**

![pareamento1](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/Pareamento1.png)

**3.2 Retrospectiva**

**Bom** | **Ruim** | **Melhorar**
------------|------------|------------
<ul><li>A integração da equipe foi boa, melhorando muito a comunicação interna</li></ul> | <ul><li>Reuniões diárias em horários ruins</li></ul> | <ul><li>Horário das reuniões diárias</li></ul> 
<ul><li>Equipe com um bom ritmo de trabalho.</li></ul> | <ul><li>Ainda a falta de comprometimento de alguns membros</li></ul> | <ul><li>Dividir tarefas de forma eficiente</li></ul>
<ul><li></li>Git ++</ul> | <ul><li>Muito trabalho para GPP nas primeiras Sprints para estar pareando junto com MDS</li></ul> | <ul><li>Fechar User Stories com antecedência</li></ul>
<ul><li>Agora MDS sabe exatamente o que GPP faz.</li></ul> | <ul><li>Horário das reuniões diárias ficou muito tarde</li></ul> | <ul><li>Assiduidade</li></ul>
<ul><li>Introdução a testes</li></ul> | <ul><li>O meio do semestre prejudicou o ritmo de alguns membros</li></ul> | <ul><li>Horário de desenvolvimento conjunto das duplas de pareamento</li></ul>
<ul><li>Mais comprometimento da equipe</li></ul> | <ul><li>Pouca pareamento presencial</li></ul> | <ul><li>Organização no tempo dedicado as matérias</li></ul>
<ul><li>Participação de MDS em reunião</li></ul> | <ul><li>Espaço de tempo curto para entregar estórias(Coisa da metodologia)</li></ul> | <ul><li>Estudo da API</li></ul>
<ul><li>Aprendizado SQLite e Android Studio</li></ul> | <ul><li>Trabalho durante o meio da semana</li></ul> | <ul></ul>
<ul></ul> | <ul><li>Banco de dados</li></ul> | <ul></ul>
<ul></ul> | <ul></ul> | <ul></ul>
<ul></ul> | <ul><li>Prazos, mais atenção nos prazos</li></ul> | <ul></ul>
<ul></ul> | <ul><li>Organização do tempo</li></ul> | <ul></ul>
<ul></ul> | <ul><li>Tempo disponível</li></ul> | <ul></ul> | <ul></ul>
<ul></ul> | <ul><li>Não tive ajuda do meu parceiro na Sprint, quando nos reunimos em um hangout foi mais para resolver problemas de ambiente.</li></ul> | <ul></ul>
<ul></ul> | <ul><li>Presença de alguns membros no Daily Scrum</li></ul> | <ul></ul>
<ul></ul> | <ul><li>Falta de motivação</li></ul> | <ul></ul>
<ul></ul> | <ul><li>Procrastinação</li></ul> | <ul></ul>

**3.3 Presenças**

![Reuniões](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/DM1.png)

### 4. Qualidade do Produto

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/development/EmerGo/imagens/Sprint01.png)

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/cobertura_sprint1.png)

**A cobertura da Sprint foi de:** 29%

### 4. Considerações e Resultados da Sprint1

  Para a primeira Sprint, o time alocou para o desenvolvimento 2 estórias de usuário e 2 estórias técnicas, totalizando 69 pontos. O critério para escolha foi baseado nas prioridades definidas pelo PO, que definiu como prioridade 1 a estória que mais agrega valor para o negócio e assim por diante. 

  No Burndown dessa sprint pode-se ver que apenas 1 estória de 13 pontos foi entregue no sexto dia da sprint. Apesar de esforço e trabalho terem sido gastos nas outras estórias elas não poderiam ainda serem consideradas prontas, pois não estavam testadas e de acordo com os critérios de aceitação. Logo o gráfico não ficou próximo ao ideal, e débitos foram deixados para a próxima sprint.

  O Velocity é a quantidade média de pontos que a equipe entrega por Sprint. A sprint 1 é a primeira, logo o velocity da equipe é total de pontos entregues na Sprint 1: 13 pontos. 

  Como 3 estórias não foram entregues, a equipe agregou apenas R$ 767,51 dos R$ 2.601,76 planejados. Os índices CPI e SPI também não foram bons. Os dois ficaram abaixo de 1, logo o projeto não está dentro dos prazos e custos planejados.  

  As métricas foram colhidas utilizando a ferramenta Mezuro, e de acordo com os índices definidos anteriormente a estória entregue está dentro do padrão de qualidade exigida e definida pelo grupo. Todas as métricas dessa sprint, como número médio de linhas e parâmetros por método,  foram excelentes ou boas. Entretanto a cobertura de testes está baixa com um total de 29% apenas, sendo que o mínimo aceito e definido pelo grupo é 85%. 

 Na reunião de Retrospectiva foram descutidos aspectos bons, ruins e a melhorar da sprint. Entre o bons podemos citar Melhora na comunicação/interação do time, o uso e organização do repositório do repositório entre outros. Como aspectos ruins temos: Horário das reuniões diárias , Falta de conhecimento da API para traçar a rota, e responsabilidade de alguns membros da equipe. Sendo assim os aspectos a serem melhorados são: Horário das reuniões diárias, Assiduidade, organização do tempo para entregar estórias mais rapidamente. 