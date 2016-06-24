# 1. Métricas

Em software, para se atingir o nível de qualidade desejado no processo de avaliação da qualidade de software, além de identificar que atributos determinam essa qualidade é também necessário identificar quais procedimentos adotar para controlar seu processo de desenvolvimento. Isso é feito através da aplicação de métricas, tornando os desenvolvedores mais conscientizados da relevância do gerenciamento e dos compromissos para com a qualidade. 

Sendo assim, a equipe do EmerGO definiu 5 métricas para monitorar o desenvolvimento do software. As métricas serão coletadas sempre ao fim da sprint. Essas métricas e suas respectivas interpretações serão descritas abaixo: 

## 1.1 Cobertura de testes por teste automatizado 

 **Descrição** | **Forma de Medição**
------------|-----------|------------
 Representa a quantidade percentual do código que está sendo coberto por testes automatizados. | Automática ao executar o Jacoco

> **Excelente (Excellent)** = Maior do que 95%;

> **Bom (Good)** = Entre 90% e 95%;

> **Regular (Regular)** = Entre 85% e 90%;

> **Preocupante (Worrying)** = Menor que 85%.


**Estratégia de Controle e Solução:** Caso seja identificado que a cobertura de testes está Regular ou Preocupante, a equipe irá manejar os recursos para aumentar a cobertura de testes.


## 1.2 Número de atributos públicos  

 **Descrição** | **Forma de Medição**
------------|-----------|------------
 Representa o número de atributos públicos. Um alto número de atributos públicos significa que os atributos estão altamente acessíveis, e isso não é um bom sinal. | Mezuro

O ferramenta Mezuro, após coletar fornece os seguintes indicadores: 

> **Excelente (Excellent)** = [0 , 1];

> **Bom (Good)** = [1 , 2];

> **Regular (Regular)** = [2 , 3];

> **Preocupante (Worrying)** = [ maior que 3] .


**Estratégia de Controle e Solução:** Para que o código passe pelos padrões de qualidade estabelecidos para o projeto, todas as métricas acima listadas devem receber as classificações “Excelente” ou “Bom”. Caso o código não corresponda à essas notas, o grupo de desenvolvimento deverá refatorá-lo para aumentar sua classificação.

## 1.3 Número médio de linhas por método

 **Descrição** | **Forma de Medição**
------------|-----------|------------
 Representa o número médio de linhas dos métodos no código. Um alto número de linhas em métodos significa que os métodos não estão coesos e podem estar realizando várias atividades.| Mezuro

O ferramenta Mezuro, após coletar fornece os seguintes indicadores: 

> **Excelente (Excellent)** = [0 , 8];

> **Bom (Good)** = [8 , 19];

> **Regular (Regular)** = [19 , 37];

> **Preocupante (Worrying)** = [ maior que 37].


**Estratégia de Controle e Solução:** Para que o código passe pelos padrões de qualidade estabelecidos para o projeto, todas as métricas acima listadas devem receber as classificações “Excelente” ou “Bom”. Caso o código não corresponda à essas notas, o grupo de desenvolvimento deverá refatorá-lo para aumentar sua classificação. Os desenvolvedores deverão quebrar os métodos, tornando-os menores e mais simples. 

## 1.4 Número médio de parâmetros por método

 **Descrição** | **Forma de Medição**
------------|-----------|------------
 Representa o número médio de parâmetros dos métodos no código. Um alto número de parâmetros em métodos sugere a criação de uma classe contendo esses dados, e transferência dos métodos para essa classe.| Mezuro

O ferramenta Mezuro, após coletar fornece os seguintes indicadores: 

> **Excelente (Excellent)** = [0 , 2];

> **Bom (Good)** = [2 , 3];

> **Regular (Regular)** = [3 , 5];

> **Preocupante (Worrying)** = [ Maior que 5].


**Estratégia de Controle e Solução:** Para que o código passe pelos padrões de qualidade estabelecidos para o projeto, todas as métricas acima listadas devem receber as classificações “Excelente” ou “Bom”. Caso o código não corresponda à essas notas, o grupo de desenvolvimento deverá refatorá-lo para aumentar sua classificação.

## 1.5 Número médio de Métodos por classe

 **Descrição** | **Forma de Medição**
------------|-----------|------------
Representa o número médio de métodos por classe. Um alto número de métodos em uma classe significa que essa classe está com muita responsabilidade, logo o princípio de responsabilidade única foi violado. | Mezuro

O ferramenta Mezuro, após coletar fornece os seguintes indicadores: 

> **Excelente (Excellent)** = [0 , 10];

> **Bom (Good)** = [10 , 17];

> **Regular (Regular)** = [17 , 27] ;

> **Preocupante (Worrying)** = [ maior que 27].


**Estratégia de Controle e Solução:** Para que o código passe pelos padrões de qualidade estabelecidos para o projeto, todas as métricas acima listadas devem receber as classificações “Excelente” ou “Bom”. Caso o código não corresponda à essas notas, o grupo de desenvolvimento deverá refatorá-lo para aumentar sua classificação.


# 2. Custos

Scrum é uma metodologia ágil para gestão e planejamento de projetos de software. Entretanto, não é definido em Scrum uma maneira de gerenciar e controlar os custos do projeto. Sendo assim, o grupo utilizou o EVM(Earned Value Management) adaptado para a metodologia Ágil chamado de AgileEVM (Agile Earned Value Management) descrito no artigo "AgileEVM – Earned Value Management in Scrum Projects" criado pelos autores Tamara Sulaiman, Brent Barton e Thomas Blackburn, para controle e monitoramento dos custos da Release 2 do projeto EmerGo. 

Abaixo estão os significados de cada Sigla e a forma de Cálculo de cada indicador. Essas tabelas foram retiradas do artigo citado anteriormente: 

![Siglas_EVM](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/SiglasEVM.png)



**Controle:** A análise será realizada toda semana ao fim da sprint. Se identificado que algum dos índices estão fora do esperado, como o EV, CPI e SPI, o grupo de gestão deverá tomar as seguintes atitudes: 

- Identificar onde está o problema e porque o time não alcançou o resultado esperado.
- Convocar o time para uma rápida reunião extra e expor a situação.   
- Traçar junto ao time de desenvolvimento uma estratégia para contorno do problema na próxima sprint. 

# 3. Quadros

## 3.1 Burndown

O gráfico de Burndown demonstra a performance da equipe comparando o que foi planejado ao que foi entregue. Através desse gráfico, é possível verificar se a equipe está à frente ou atrás do cronograma para que sejam tomadas as medidas necessárias para adaptação, se necessário.

## 3.2 Velocity

Em prol de medir a velocidade de desenvolvimento do time, ou sua produtividade, é somada a quantidade de pontos entregues e se divide esta soma pela quantidade de sprints consideradas. Estas métricas são registradas no quadro de acompanhamento de Velocity

## 3.3 Pareamento

A metodologia XP (Extreme Programing) tem como um de seus fundamentos a programação em pares. Toda Sprint, um par de desenvolvedores deverá trabalhar em conjunto na solução de um mesmo problema, alternando quem está codificando e quem está observando. As duplas devem rotacionar para manter a visão imparcial dos desenvolvedores, e as duplas de cada Sprint são registradas no quadro de pareamento.

## 3.4 Frequência

A presença dos integrantes nas reuniões é de suma importância para uma comunicação eficiente e para medir o nível de compromisso de cada um com o projeto. As presenças de cada um durante as reuniões, e isto inclui as *stant-up meetings*, é registrada no quadro de frequência.

## 3.5 Retrospectiva

A retrospectiva é feita ao final de cada sprint para coletar as perspectivas de cada membro da equipe de o que foi bom e ruim durante a sprint e o que deve melhorar. Ela é feita de forma anônima, para que cada integrante possa falar livremente. Ao final todas as opiniões são compiladas e disponibilizadas no quadro de retrospectiva, que é atualizado a cada fim de Sprint. 

## 3.6 Kanban

O Kanban é um framework desenvolvido pela Toyota, por volta da década de 50, para apoiar o controle de produção da empresa (Ohno, 1997). Baseada no sistema de fabricação Just in Time, que tem como objetivo à fabricação somente da quantidade necessária para o momento, evitando assim estoques excedentes (Anderson, 2010).

Após cinco décadas, Anderson (2010) percebeu que o Kanban possuía um potencial para sanar alguns dos problemas que ocorrem durante o desenvolvimento de software. Este framework visa expor e identificar os gargalos no fluxo de trabalho para que assim seja possível aperfeiçoar este fluxo. 

O Kanban é geralmente um quadro branco, dividido em várias colunas onde se colam post-it nele. Esses post-it são os itens que irão caminhar no fluxo do Kanban, isto é, pelas colunas. Os post-it no contexto de software geralmente são tarefas que devem ser realizadas para completar um objetivo maior, como uma história de usuário  por exemplo, e as colunas geralmente são as situações dessas tarefas.

No quadro Kanban do time Emergo existem quatro colunas, a de backlog do produto, backlog da sprint, itens já sendo tratados e itens completos. O processo é que cada dupla de desenvolvedores puxe uma história para si em vez de ter uma história atribuída a ele seguindo a ordem de prioridade.

O quadro dá  uma maior visibilidade do andamento do projeto e possui todas as estórias de  usuário. 

# 4. Integração Contínua 

Integração contínua é uma prática utilizada no desenvolvimento de software onde posibilita que membros de uma equipe integram seu trabalho frequentemente, possibilitando a detecção de erros o mais rápido possível, assim assegurando que o código continue consistente. 

A ferramenta usada utilizada no projeto Emergo foi o Jenkins. Jenkins é uma ferramenta multiplataforma Open Source baseada no projeto Hudson. Basicamente o Jenkins funciona como um servidor de integração continua onde é possível executar builds para diversos projetos automaticamente.

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/jenkins_1.png)

![](https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/jenkins_2.png)
