# 1. Objetivos

O objetivo desse documento é fazer uma análise geral do projeto. Aqui será abordado detalhes da Release 1 e Release 2. 

# 2. Processo de Desenvolvimento

A Release 1 foi desenvolvido seguindo o RUP(Rational Unified Process) e PMBok. Já a Release 2 foi desenvolvida baseada nas metodologias Scrum e XP. 

# 3. Visão Geral do Projeto:
<a href="https://docs.google.com/presentation/d/1DFJ2HQwHmQzca3y7gKxebTRtDNtrz-DrfVrpDmCHmYc/edit?usp=sharing"><img src="https://github.com/fga-gpp-mds/2016.1-Emergo/blob/a5ac086786ed0bfaa1a7f605ca2046094cf31271/EmerGo/imagens/EmerGO_ProjectModelCanvas.PNG?raw=true" /></a>


# 4. Escopo 

**Traçar rota para uma US selecionada:** a partir da localização do usuário é traçada uma rota até a US selecionada;

**Ligar para emergência automaticamente e traçar rota para US mais próxima:** quando a opção “emergência” for selecionada a ligação é realizada automaticamente para o SAMU, além de traçar uma rota para a US mais próxima;

**Visualizar lista de USs:** possibilita o usuário visualizar todas as USs cadastradas, ou em forma de lista ou em drop pin no mapa;

**Verificar informações sobre USs:** tanto por drop pin ou pela lista, o usuário consegue visualizar informações como endereço e tipo de atendimento;

**Cadastrar informações básicas de saúde do usuário:** disponibiliza a opção de cadastro de informações básicas de saúde, como tipo sanguíneo e alergias;

**Enviar SMS automático:** Envia SMS aos contatos de emergência salvos;

**Widget na tela de bloqueio:** mesmo com a tela bloqueada o usuário pode entrar no aplicativo pelo widget, sendo que ao entrar pela tela de bloqueio já entra como opção de “emergência” e já traça a rota para a US mais próxima e efetua a ligação para o SAMU.

# 5. Resultado final do acompanhamento do Backlog do Projeto

<a href="https://github.com/fga-gpp-mds/2016.1-Emergo/wiki/Backlog-do-Produto"><img src="https://raw.githubusercontent.com/fga-gpp-mds/2016.1-Emergo/273871587efceee960b7f1eb0a27b06a48364528/EmerGo/imagens/A-Proj.PNG"></a>

*Clique para acessar o Backlog do Produto*




# 6. Burndown final do projeto:

<a href="https://docs.google.com/spreadsheets/d/1N5r7tyeCPgOZCIBjbfQtPS2ubxr1cSLS6robmHFninM/edit#gid=390303214"><img src="https://github.com/fga-gpp-mds/2016.1-Emergo/blob/master/EmerGo/imagens/Burndown_projeto.PNG?raw=true"></a>


# 7. Feedback do Time 

**Ferramentas de Desenvolvimento:**

* Android Studio: Esta ferramenta possui várias funcionalidades que facilitam no desenvolvimento do aplicativo, tais como, criação automática de métodos e constantes. Todavia, é uma ferramenta instável pelo fato de que constantemente a Google lança uma nova versão deste e algumas funcionalidades, por exemplo, a conexão com o nova versão do Firebase só funciona na versão 2.2 ou mais novas. Se o código for gerado em diferentes versões diferentes desta ferramenta podem conter bugs por incompatibilidade de versões.

* Git: A ferramenta de gerenciamento de controle de versão mais utilizada no mundo. Usado por todos os membros do grupo para que o código feito pudesse ser compartilhado e desenvolvido. Como fora a primeira experiência com a ferramenta para alguns integrantes do grupo, no começo do projeto a experiência com a ferramenta não foi de muita ajuda, em certas situações chegou a atrapalhar. Contudo com o desenrolar do projeto a habilidade para com a ferramenta fora melhorada e foi de grande ajuda para o término do mesmo.

* Mezuro: É uma ferramenta _open source_ utilizada para colher métricas do projeto. A ferramenta funcionou durante 3 sprints, porém, demorava muito para retornar as informações de métricas para o usuário que o utilizava. Por algum motivo o Mezuro parou de funcionar nas duas últimas sprints impossibilitando a colheita das métricas.

* Espresso: Ferramenta utilizada para testes de interface e possui fácil instalação e utilização. Os testes são automatizados e refletem um usuário real. De grande importância para a cobertura, qualidade do código e para o relatório de cobertura de teste. 

* Jacoco: Ferramenta utilizada para gerar relatório de cobertura de teste, que tem a importância de mensurar a cobertura do código. O relatório é bem específico e cobre todas classes do código, e mostra quais métodos foram e não foram testados. De grande importância por situar toda a equipe, entretanto, se teve algumas dificuldades por as vezes ter os mesmos testes rodados, e se obter diferentes relatórios com variação de cobertura. As vezes ocorria a varia

* Jenkins: É servidor open-source de Integração Contínua e pode ser rodado de forma standalone (como uma aplicação isolada) ou como uma web aplicação dentro de um servidor web com suporte Java.

* Firebase: É uma ferramenta utilizada como Banco de Dados _real-time_ e é mantida na nuvem. Isso facilita a atualização dos dados utilizados no nosso contexto. Se os dados abertos forem atualizados eles serão convertidos pelo _Parser_ e mantidos no Firebase. Isto facilita a atualização dos dados, pois, não será necessário a atualização do aplicativo no Google Play para atualizar os dados nos celulares dos clientes.

**Disciplina:**

GPP:Foi uma disciplina que sem dúvida nos trouxe um acréscimo gigante de conhecimento. Entretanto a disciplina é confusa em relação a sobre o que é esperado como resultado do trabalho, e muitas vezes irreal. A professora também muitas vezes supõe que os alunos já sabem o que devem fazer, entretanto muitos dos alunos não conhecem a dinâmica da disciplina e ficam totalmente perdidos. 

MDS: É uma disciplina bastante puxada, mas muito interessante pela metodologia aplicada juntamente com a junção da disciplina de GPP. Por ser muita prática, e estar em constante contato com todo o grupo, a disciplina ensina mais do que qualquer teoria que o trabalho em equipe, a união e a comunicação devem ser prezadas para que se obtenha o sucesso do projeto, tanto pessoal quanto acadêmico.

Como feedback os testes passados em sala de aula não deveriam ter o peso que tem na matéria, já que por ter bastante coisa para fazer durante todo o semestre, estudar direito para os testes se torna inviável. E as alterações da Wiki da primeira release deveriam valer pontuação como incentivo e para obrigar todos os grupos corrigirem os principais erros e não induzir os próximos nos mesmos erros. Situação que ocorreu com o nosso projeto na primeira release no caso, pelo pouco conhecimento em arquitetura de software, se cometeu os mesmos erros de grupos anteriores que não corrigiram os mesmos.

**Quadros:** A utilização dos quadros físicos não foi tão eficiente para a equipe, já que houve um pequeno atraso na impressão dos mesmos.Entretanto a utilização online dos quadros foi de grande ajuda para uma visão compartilhada do time da situação atual do projeto. 













