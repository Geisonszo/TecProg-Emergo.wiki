# Sprint 3

### 1. Planejamento da Sprint

**1.1 Papéis da Sprint**

Papel | Integrante
----------|----------
Scrum Master |Laura
Product Owner | Marcos
Updater | Dandara
Tracker | Isaac
Commiter | Geison
Desenvolvedor | <ul><li>André</li><li>Naiara</li><li>Leonardo</li><li>Matheus</li><li>Gabriel</li><li>Victor</li></ul>

**1.2 Backlog da Sprint**

**Identificador** | **História** | **Pontuação**| **Responsável**
------------|------------|------------|------------
**US001** | Eu, como usuário, desejo visualizar uma rota para a US mais próxima, para chegar mais rápido a um hospital em caso de emergência | 40  | Leonardo e Marcos
**US003** | Eu, como usuário, desejo iniciar uma ligação para o SAMU para garantir que eu tenha acesso a socorro emergencial | 20  | Gabriel e Matheus
**US004** | Eu como usuário desejo pesquisar uma US específica para visualizar suas informações | 05  | André
**US008** | Eu, como usuário, desejo manter 3 contatos de emergência para que meus contatos sejam notificados em casos de emergência. | 13  | Naiara e Victor

* Pontuação Planejada para a Sprint: **13 pontos**
* Débito da Sprint anterior para essa sprint: **65 pontos**
* Arquivadas: **24 pontos**

**Critérios de Aceitação das Histórias de Usuário**

**US** | **Critérios de Aceitação**
------------|------------
**US001** | <ul><li>No mapa devem ser mostrados somente USs da região, excluindo clínicas e outros que não sejam de cunho emergencial</li><li>A rota deve ser feita para a US mais próxima do usuário, excluindo as demais que se encontram na região.</li><li>O Google Maps deve ser aberto com a rota traçada até a US de destino.</li></ul>
**US003** | <ul><li>Essa ligação deve ser realizada após 3 segundos no modo de emergência.</li><li>Ao mesmo tempo em que a ligação é realizada, o aplicativo deve também traçar uma rota para a US mais próxima.</li></ul>
**US004** | <ul><li> Na tela que contém a lista de USs, deve existir um espaço onde o usuário entra com o texto e clica em pesquisar. </li><li>O aplicativo deve exibir todo os resultados para a pesquisa. </li><li>Se não existir a US pesquisada pelo usuário deverá ser exibida uma mensagem informando isso ao usuário.</li></ul>  
**US008** | <ul><li>Deve existir uma tela onde o usuário pode visualizar, incluir, alterar ou editar seus contatos de emergência </li><li>O número máximo de contatos de emergência que podem ser adicionados deve ser 3.</li><li> O aplicativo não deve permitir que o usuário insira um contato que já exista.</li><li> O aplicativo deve exibir uma mensagem de sucesso ou de falha após inserção do contato. </li></ul> 
 


### 2. Resultados

**Acompanhamento do projeto**

<a href="https://github.com/fga-gpp-mds/2016.1-Emergo/wiki/Backlog-do-Produto"><img src="https://raw.githubusercontent.com/fga-gpp-mds/2016.1-Emergo/a8f81a60b97a9a446a6e9e70107e8c4cf898b4e7/EmerGo/imagens/A-S03.PNG"></a>

*Clique na imagem para acessar o Backlog do Projeto*

\* Apesar de ser dívida técnica, não está entre as atividades da sprint.

**2.1 Burndown**

<a href="https://docs.google.com/spreadsheets/d/1N5r7tyeCPgOZCIBjbfQtPS2ubxr1cSLS6robmHFninM/edit#gid=1259720967"><img src="https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/S03.PNG"></a>

\* Para maiores informações, clique na imagem.

**2.2 Velocity**

![V3](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/V3.png)

**2.3 EVM**

![EVM3](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/EVM3.png)

![siglas](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/SiglasEVM.png)

### 3. Quadros

**3.1 Pareamento**
![pareamento3](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/Pareamento3.png)

**3.2 Retrospectiva**

**Bom** | **Ruim** | **Melhorar**
------------|------------|------------
<ul><li>Mais estórias encaminhadas e/ou terminadas</li></ul> | <ul><li>Falta de comprometimento de alguns membros</li></ul> | <ul><li>Maior assiduidade do time</li></ul>
<ul><li>Maior produtividade nessa sprint</li></ul> | <ul><li>A comunicação tá fraca</li></ul> | <ul><li>Maior foco para finalizar antes do tempo</li></ul>
<ul><li>Desenvolveremos mais estórias do que nas prévias sprints</li></ul> | <ul><li>Temos só 12 dias para fazer 6 US</li></ul> | <ul><li>Comunicação</li></ul>
<ul><li>Mais interação das duplas</li></ul> | <ul><li>Ainda devemos entregar mais histórias do que estamos entregando</li></ul> | <ul><li>Agilizar trabalho</li></ul>
<ul><li>Aprendizagem de testes</li></ul> | <ul><li>Ambiente</li></ul> | <ul><li>Ambiente</li></ul>
<ul><li>Bastante pontos entregues</li></ul> | <ul><li>Demora de alguns membros a engajar nesta sprint</li></ul> | <ul><li>Testes com espresso e Jacoco</li></ul>
<ul><li>Todos compareceram à reunião</li></ul> | <ul><li>Falta de tempo para estudo e programação</li></ul> | <ul><li>Estórias muito complexas</li></ul> | <ul><li>Foco da equipe</li></ul> | <ul><li>Planejamento de tarefas</li></ul>
<ul><li>A maior parte do grupo conseguiu entregar suas respectivas estórias</li></ul> | <ul><li>Consegui entregar todos os testes feitos</li></ul> | <ul><li>Participação de GPP no pareamento</li></ul>
<ul><li>Voltar ao Google Maps</li></ul> | <ul><li>Desenvolvimento das estórias</li></ul> | <ul><li>Bugs</li></ul>
<ul></ul> | <ul><li>Gerenciamento</li></ul> | <ul><li>Aprender melhor como testar as estórias</li></ul>
<ul></ul> | <ul><li>Falta de comprometimento de alguns integrantes</li></ul> | <ul><li>Estudo dos testes</li></ul>
<ul></ul> | <ul><li>Falta de tempo para estudo e programação</li></ul> | <ul><li>Organização e planejamento</li></ul>
<ul></ul> | <ul><li>Estórias muito complexas</li></ul> | <ul><li>Integração</li></ul>
<ul></ul> | <ul></ul> | <ul><li>Foco da equipe</li></ul>


**3.3 Presenças**
![DM3](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/DM3.png)

### 4. Qualidade do Produto

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/Sprint3.png)

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/cobertura_sprint3.png)

**A cobertura da Sprint foi de:** 41%


### 5. Considerações e Resultados da Sprint3

Embora tenham sido planejados apenas 13 pontos para a Sprint 3, muitas histórias estavam atrasadas e o time focou em terminar estas histórias. No total, 78 pontos foram realizados, então o time descontou 65 pontos dos pontos atrasados. 
Quanto às métricas, houve um grande problema no número médio de linhas por método. Existia um método de 400 linhas que foi commitado por erro de um integrante, pois deveria ter sido apagado, e outro método “On create” onde são definidos os componentes da tela que não deveriam ser separados, o que resultou em um método muito grande. De resto, todos os valores foram excelentes, o que sugere que as classes estão fáceis de entender (um bom número de métodos por classe), que seus métodos não precisam se transformar em outra classe pois recebem poucos parâmetros o código está com um número de atributos públicos irrisório.

Em respeito ao custos, é visível a melhoria em relação às sprints passadas, mas ainda assim deixa a desejar. O valor agregado está abaixo do planejado e do real porque haviam muitas estórias atrasadas, o que sugere que a equipe era muito inexperiente quando começaram a planejar os pontos e as estórias por sprint, pegando mais estórias do que realmente eram capazes de desenvolver, e os índices SPI e CPI retratam este atraso e prejuízo respectivamente. Esta Sprint focou em diminuir este atraso e preparar melhor o terreno para que as próximas sprints tenham sucesso.
