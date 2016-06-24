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


* Pontuação Planejada para a Sprint: **41 pontos**
* Débito da Sprint anterior para essa sprint: **40 pontos**
* Arquivadas: **16 pontos**

**Critérios de Aceitação das Histórias de Usuário**

**US** | **Critérios de Aceitação**
------------|------------
**US001** | <ul><li>No mapa devem ser mostrados somente USs da região, excluindo clínicas e outros que não sejam de cunho emergencial</li><li>A rota deve ser feita para a US mais próxima do usuário, excluindo as demais que se encontram na região.</li><li>O Google Maps deve ser aberto com a rota traçada até a US de destino.</li></ul>
**US003** | <ul><li>Essa ligação deve ser realizada após 3 segundos no modo de emergência.</li><li>Ao mesmo tempo em que a ligação é realizada, o aplicativo deve também traçar uma rota para a US mais próxima.</li></ul>
**US004** | <ul><li> Na tela que contém a lista de USs, deve existir um espaço onde o usuário entra com o texto e clica em pesquisar. </li><li>O aplicativo deve exibir todo os resultados para a pesquisa. </li><li>Se não existir a US pesquisada pelo usuário deverá ser exibida uma mensagem informando isso ao usuário.</li></ul>  
**US006** | <ul><li>A partir da página que contém as informações da US, deve existir um botão que ao ser clicado traça uma rota para aquela US específica. </li></ul>
**TS001** | <ul><li>Deve ser mantido o uso do SQlite.  </li><li> O aplicativo deve baixar apenas uma vez,no caso na primeira, os dados das Unidades de saúde. </li><li> Todos os dados do aplicativo devem ser centralizados em um único Banco de Dados. </ul>  


### 2. Resultados

**Acompanhamento do projeto**

<a href="https://github.com/fga-gpp-mds/2016.1-Emergo/wiki/Backlog-do-Produto"><img src="https://raw.githubusercontent.com/fga-gpp-mds/2016.1-Emergo/a8f81a60b97a9a446a6e9e70107e8c4cf898b4e7/EmerGo/imagens/A-S02.PNG"></a>

*Clique na imagem para acessar o Backlog do Projeto*

\* Foi descoberto que a US06 depende da US01, então ela foi arquivada até que a US01 seja concluída
\* Apesar de ser dívida técnica, não está entre as atividades da sprint.


**2.1 Burndown**

<a href="https://docs.google.com/spreadsheets/d/1N5r7tyeCPgOZCIBjbfQtPS2ubxr1cSLS6robmHFninM/edit#gid=1571704745"><img src="https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/S02.PNG"> </a>

\* Para maiores informações, clique na imagem.

**2.2 Velocity**

![Velocity2](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/V2.png)

**2.3 EVM**

![EVM2](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/6f7072abfb652491363d4aab438429f464a154ad/EmerGo/imagens/EVM2.png)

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

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/development/EmerGo/imagens/Sprint01.png)

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/cobertura_sprint2.png)

**A cobertura da Sprint foi de:** 29%


### 5. Considerações e Resultados da Sprint 2

Para a segunda sprint, o time alocou para o desenvolvimento a estória de usuário US001 que ficou de pendência da sprint 1, com o acréscimo de mais 3 estórias de usuários e 1 estória técnica, totalizando 81 pontos. O critério de escolha das estórias foi definido de acordo com as prioridades definidas pelo PO da sprint.

Analisando o gráfico de burndown, observa-se que desde o início da sprint o burndown realizado se difere bastante do planejado, e ao término da sprint somente 1 estória de 8 pontos foi entregue no segundo dia da sprint. Apesar de todo o esforço e trabalho realizado nas outras estórias, as mesmas não poderiam ser consideradas prontas pois não estavam testadas e/ou de acordo com os critérios de aceitação estabelecidos pelo PO. Sendo assim, tais estórias ficam como débitos para as próximas sprints.

Em relação ao velocity, a sprint 2 teve um velocity abaixo do que foi feito na sprint 1. Isso se deve ao fato de que apenas 1 estória de 8 pontos foi entregue, logo o velocity da equipe foi de 10.5 pontos

Como 4 estórias não foram entregues, a equipe agregou apenas R$1.241,03 dos R$5.203,52 planejados. Os índices CPI e SPI tiveram queda em relação a sprint 1 sendo os dois de 0.24, ou seja, mostrando que o projeto não está dentro dos prazos e custos planejados.

As métricas continuam com os mesmos valores da sprint 1, ou seja, estão dentro dos parâmetros aceitados não sendo necessário gerar tomadas de decisões para as próximas sprints em relação ao código com base nas métricas. A cobertura de código continua igual a 29%, o que é um fator agravante visto que o mínimo aceito pelo grupo é de 85%.

