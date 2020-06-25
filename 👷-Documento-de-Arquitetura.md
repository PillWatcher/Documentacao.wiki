<p align="center">
  <img src="./images/undraw_building_blocks_n0nc.svg" alt="Research" width="738">
</p>

## Documento de Arquitetura

### 1. Introdução

<p align="justify">
Este projeto tem como propósito automatizar a realização de medicação aos pacientes de lar de idosos. Encontra-se neste documento os padrões arquiteturais adotados para demonstrar e especificar o funcionamento da arquitetura para que o sistema seja desenvolvido.
</p>


#### 1.1. Finalidade

<p align="justify">
Este documento fornece uma visão geral arquitetural abrangente da Pillwatcher, utilizando diversas visões arquiteturais e diagramas para representar as funcionalidades e processos que compõem o sistema. O objetivo deste documento é capturar e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao projeto.
</p>


#### 1.2. Escopo

<p align="justify">
O sistema em desenvolvimento proporcionará a automatização de processos repetitivos para enfermeiros. Este documento aborda os padrões arquiteturais escolhidos para o desenvolvimento do projeto, com o objetivo de fornecer um método ágil e conclusivo para o acompanhamento da saúde de pacientes. Será exposto nesse documento toda a lógica de construção do sistema, como também, tecnologias utilizadas, implementação, ambientes de trabalho e frameworks.
</p>


#### 1.3. Definições, acrônimos e abreviações

|Sigla|Significado|
|----|------|
|HTML|Hypertext Markup Language (Linguagem de Marcação de Hipertexto)|
|HTTP|Hypertext Transfer Protocol (Protocolo de Transferência de Hipertexto)|
|SQL|Structured Query Language (Linguagem de Consulta Estruturada)|
|WSGI|Web Server Gateway Interface (Porta de Entrada do Servidor Web)|
|API|Application Programming Interface (Interface de Programação de Aplicações)|

#### 1.4. Referências

Microsserviços em poucas palavras. ThoughtWorks. Disponível em: (https://goo.gl/AQNy6p). Acesso em: 28 de março de 2018.

#### 1.5. Visão geral

<p align="justify">
O documento tem como intuito abordar de forma detalhada e clara sobre os requisitos do software Pillwatcher, bem como as tecnologias utilizadas para o desenvolvimento do mesmo. Para isso, o documento se estrutura na apresentação do escopo, a definição de arquitetura das tecnologias utilizadas, as metas e restrições que o projeto possui, a visão de dados e lógica utilizada para a elaboração da arquitetura do projeto. Para melhor visibilidade, diagrama de dados e representações gráficas do caso de uso estão representados em seus respectivos tópicos.
</p>


### 2. Representação da arquitetura 

#### 2.1. Definição arquitetural das tecnologias utilizadas
<p align="justify">
Descreve cada visão que esse documento tem, como a visão de caso de uso, lógica, de dados e de deploy.
<p>

##### 2.1.1. React
A implementação do front-end da Pillwatcher será em React. Alguns dos principais pilares do React são: 

<!-- * Component: 
<p align="justify"> 
Uma parte fundamental na elaboração do software, tendo em vista que o React é “orientado a componentes”. Os componentes originam uma comunicação entre os serviços e templates de determinada funcionalidade. O Componente Raíz (Root Component) possui tudo o que a aplicação contiver. Uma vantagem nessa divisão da aplicação em pequenas partes, é observada na execução de testes, pois fica mais simples efetuar testes para um pequeno agrupamento do que um maior e mais complexo.</p>

* Module:
<p align="justify">
No React, o módulo é um meio para juntar componentes, pipes, que são uma maneira de escrever transformações de valor de exibição que você pode declarar em seu HTML, diretivas, que são marcadores em um elemento DOM (como um atributo) que informam ao React para anexar um comportamento especificado a um elemento existente, e serviços que são relacionados de tal forma que podem ser combinados para criar uma aplicação.</p>

* Services:
<p align="justify">
Services são classes que encapsulam alguma funcionalidade e as deixam visíveis para um ou mais componentes por meio de injeção de dependência, ou seja uma dependência de classes, não deveríamos instanciar outra classe manualmente. Essa maneira de estocar as funcionalidades resulta no reuso de código na aplicação.</p>

* Template:
<p align="justify">
São definidos para originar uma view para que o usuário seja capaz de visualizar dados dos componentes. O template possui HTML e diretivas, que dialogam com o React e dizem como renderizar os dados.</p>

* Metadata:
<p align="justify">	
Metadata diz ao React 2 como processar uma classe, é uma anotação responsável por fazer o mapeamento entre componente e template.</p>

* Data Binding:
<p align="justify">
Data Binding é como o React 2 faz para manter sincronizado os dados da tela com os dados do componente. Existem três tipos de Data Binding:
O primeiro é o chamado de interpolação (interpolation), e apenas exibe na tela os dados do atributo contido entre chaves duplas ‘{{ }}’.
O segundo chamamos de bind por propriedade (property binding), que associa um valor para uma variável visível no escopo do React 2.
O terceiro é chamado de bind de evento (event binding), que é usado para adicionar uma ação a um elemento. No caso acima ao clicar no botão o método ‘listar’ e’ chamado.</p>

* Routing:
<p align="justify">
React Routing é um poderoso sistema de rotas do JavaScript, construído e mantido pela equipe de desenvolvedores React, pode ser instalada a partir do pacote @React/router. Fornece uma biblioteca de routing completa com a possibilidade de ter múltiplas rotas de saída, combinando estratégias e caminhos diferentes, possui fácil acesso aos parâmetros de rota e também, uma rota de segurança para proteger componentes de algum acesso não autorizado.</p>
     -->

<!-- Para ilustrar melhor a arquitetura do React temos a seguinte imagem:
<p align="center">
  <img width="460" height="300" src="./images/andular_architecture.png">
</p> -->

##### 2.1.2. Spring Boot
Spring Boot é uma framework desenvolvida em Java baseada em _beans_:
<!-- * Jinja2: <p align="justify">É um template engine escrito em Python que possui a tarefa de renderizar templates. Possui a implementação da maioria das coisas necessárias na construção de templates html e além disso é muito fácil de ser customizado com template filters, macros, por exemplo.</p>

* WerkZeug:<p align="justify"> Biblioteca para desenvolvimento de apps WSGI que é a especificação universal de como a interface deve ser entre um app Python e um web server. Ela possui a implementação básica deste padrão para interceptar requests e lidar com response, controle de cache, cookies, status HTTP, roteamento de urls e também conta com uma poderosa ferramenta de debug.</p>

* Good Intentions:<p align="justify"> Explora bem o mundo pythonico, nos quesitos de legibilidade ele também tenta seguir as premissas do Zen do Python e dentro dessas boas intenções nós temos o fato dele ser um micro-framework deixando que você tenha liberdade de estruturar seu app da maneira que desejar.</p> -->

##### 2.1.3. MySQL

<p align="justify">
É um dos bancos de dados mais utilizados do mundo em aplicações web, uma vez que é fácil de usar, possui alta confiabilidade e com alto desempenho. O MySQL Workbench é uma das ferramentas visuais utilizadas para manipulação de dados SQL. Com ela, os desenvolvedores possuem maior facilidade para visualização, modelagem, desenvolvimento e administração de dados, tornando possível também a conversão de dados para mais de um tipo de plataforma, como Windows, Linux e outros.</p>
<p>No projeto em questão, o MySQL será utilizado para a criação do banco de dados da Pillwatcher, onde os dados dos pacientes e dos testes ficarão armazenados de forma a serem melhor administrados pelo cliente. Além disso, permitirá o uso do software na plataforma escolhida pelo cliente, sem que haja perda de informações.
</p>


#### 2.3. Arquitetura de Microservice
<p align="justify">A arquitetura de microsserviços se difere do sistema monolítico devido sua abordagem, que separa uma aplicação única em pequenos serviços independentes. Os serviços se comunicam entre si diretamente, possuindo assim, vantagens como a capacidade de se trabalhar em diferentes linguagens, deixar a manutenção do código mais fácil de ser executada, entre outros.
</p>

### 3. Metas e restrições da arquitetura

<p align="justify">
Por ser uma aplicação web/app, a Pillwatcher precisa de conexão com a internet e deve estar apta para uso nos navegadores Mozilla Firefox, Google Chrome, Safari, etc.</p>
<p>O software deve ser de fácil entendimento para o cliente, uma vez que o seu uso deverá proporcionar uma redução de tempo para medicação dos seus pacientes. Para isso, o uso do React no desenvolvimento da interface permite a criação de ambientes amistosos para uma boa interação com o usuário.
</p> 

### 4. Visão lógica

A visão lógica engloba todos os componentes presentes no sistema assim como suas comunicações.


### 6 Visão de deploy

O deploy das imagens docker dos microserviços será feito no Heroku por meio do Travis CI.


O Jenkins criará a imagem Docker e enviará ao **Container Registry** da AWS. O **Kubernetes Engine** será responsável por fazer a implantação dos aplicativos e gerenciar os **pods**. 