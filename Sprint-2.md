# Sprint 2

### 1. Planejamento da Sprint

**1.1 Papéis da Sprint**

Papel | Integrante
----------|----------
Scrum Master | Marcos
Product Owner | Dandara
Updater | Isaac
Tracker | Geison
Commiter | Laura
Desenvolvedor | <ul><li>André</li><li>Naiara</li><li>Leonardo</li><li>Matheus</li><li>Gabriel</li><li>Victor</li></ul>

**1.2 Backlog da Sprint**

**Identificador** | **História** | **Pontuação** | **Responsáveis**
------------|------------|------------|------------
**US001** | Eu, como usuário, desejo visualizar uma rota para a US mais próxima, para chegar mais rápido a um hospital em caso de emergência | 40 | Leonardo 
**US003** | Eu, como usuário, desejo iniciar uma ligação para o SAMU para garantir que eu tenha acesso a socorro emergencial | 20 | Gabriel e Laura
**US004** | Eu como usuário desejo pesquisar uma US específica para visualizar suas informações | 05 | Matheus e André
**US006** | Eu como usuário desejo visualizar a rota para uma US específica, a partir das suas informações para conseguir chegar nela | 08 | Marcos e Naiara
**TS001** | Eu como desenvolvedor desejo refatorar o Banco de Dados para que o mesmo pare de salvar dados duplicados. | 08 | Victor e Dandara

* Pontuação Total da Sprint: **81 pontos**

**Critérios de Aceitação das Histórias de Usuário**

**US** | **Critérios de Aceitação**
------------|------------
**US001** | <ul><li>No mapa devem ser mostrados somente USs da região, excluindo clínicas e outros que não sejam de cunho emergencial</li><li>A rota deve ser feita para a US mais próxima do usuário, excluindo as demais que se encontram na região.</li><li>O Google Maps deve ser aberto com a rota traçada até a US de destino.</li></ul>
**US003** | <ul><li>Essa ligação deve ser realizada após 3 segundos no modo de emergência.</li><li>Ao mesmo tempo em que a ligação é realizada, o aplicativo deve também traçar uma rota para a US mais próxima.</li></ul>
**US004** | <ul><li> Na tela que contém a lista de USs, deve existir um espaço onde o usuário entra com o texto e clica em pesquisar. </li><li>O aplicativo deve exibir todo os resultados para a pesquisa. </li><li>Se não existir a US pesquisada pelo usuário deverá ser exibida uma mensagem informando isso ao usuário.</li></ul>  
**US006** | <ul><li>A partir da página que contém as informações da US, deve existir um botão que ao ser clicado traça uma rota para aquela US específica. </li></ul>
**TS001** | <ul><li>Deve ser mantido o uso do SQlite.  </li><li> O aplicativo deve baixar apenas uma vez,no caso na primeira, os dados das Unidades de saúde. </li><li> Todos os dados do aplicativo devem ser centralizados em um único Banco de Dados. </ul>  


### 2. Resultados

**2.1 Burndown**

![Burndown](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/S02.PNG)

**2.2 Velocity**

![Velocity2](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/V2.png)

**2.3 EVM**

![EVM2](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/EVM2.png)

![Siglas](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/SiglasEVM.png)

### 3. Quadros

**3.1 Pareamento**
![Pareamento2](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/Pareamento2.png)

**3.2 Retrospectiva**

**Bom** | **Ruim** | **Melhorar**
------------|------------|------------
<ul><li>Os quadros ficaram prontos</li></ul> | <ul><li>Estórias não finalizadas</li></ul> | <ul><li>A entrega das estórias implementadas e testadas</li></ul> 
<ul><li>Instalação do Expresso e Jacoco</li></ul> | <ul><li>Falta de comunicação entre os pares</li></ul> | <ul><li>Produtividade e comunicação</li></ul>
<ul><li>Conclusão da primeira estória de usuário com a cobertura de testes</li></ul> | <ul><li>Falta de organização na hora de determinar os pares</li></ul> | <ul><li>Seguir o processo mais a risca</li></ul>
<ul><li>Número de commits aumentaram</li></ul> | <ul><li>Desenvolvimento das estórias</li></ul> | <ul><li>Melhorar a cobertura de testes</li></ul>
<ul><li>Conhecimento de Android evoluiu</li></ul> | <ul><li>Testes não executados com frequência</li></ul> | <ul><li>Interesse dos desenvolvedores</li></ul>
<ul><li>Problemas com o banco de dados resolvidos</li></ul> | <ul><li>Muitas pessoas adoeceram causando cancelamento de reunião</li></ul> | <ul><li>Participação nas reuniões diárias</li></ul>
 | <ul><li>Problemas com o Gradle</li></ul> | <ul><li>Atualizar Firebase no projeto</li></ul>
 | <ul><li>Processo no Zenhub não sendo seguido corretamente</li></ul> | <ul><li>Fazer as estórias mais rápidas para sobrar maior tempo com a parte de testes</li></ul>


**3.3 Presenças**

![DM2](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/DM2.png)

### 4. Qualidade do Produto

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/cobertura_sprint2.png)

### 5. Considerações e Resultados da Sprint2