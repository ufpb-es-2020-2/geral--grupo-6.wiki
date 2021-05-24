## 1. Onde estão os times de desenvolvimento?

A Uber possui 13 centros de tecnologias, sendo eles em:

* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-united-states_1f1fa-1f1f8.png" height="25px"> Louisville
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-united-states_1f1fa-1f1f8.png" height="25px"> New York
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-united-states_1f1fa-1f1f8.png" height="25px"> Palo Alto
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-united-states_1f1fa-1f1f8.png" height="25px"> Pittsburgh
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-united-states_1f1fa-1f1f8.png" height="25px"> São Francisco
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-united-states_1f1fa-1f1f8.png" height="25px"> Seattle
* <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/Flag_of_the_Netherlands.svg/1200px-Flag_of_the_Netherlands.svg.png" height="15px"> Amsterdã 
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-france_1f1eb-1f1f7.png" height="25px"> Paris
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-bulgaria_1f1e7-1f1ec.png" height="25px"> Sofia
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-lithuania_1f1f1-1f1f9.png" height="25px"> Vilnius
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-india_1f1ee-1f1f3.png" height="25px"> Bangalore 
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-india_1f1ee-1f1f3.png" height="25px"> Hyderabad 
* <img src="https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/279/flag-brazil_1f1e7-1f1f7.png" height="25px"> São Paulo

## 2. Cultura

<P align="justify"> A Uber procura seguir uma cultura na qual busca oferecer o melhor para seus colaboradores. Esta cultura está caracterizada pelo pertencimento, na qual tenta consolidar com os colaboradores, uma identificação com os produtos, com a marca e com os ideais da empresa.</p>
<P align="justify">Devido a COVID-19 e a mudança do escritório para o home office, a empresa precisou se adaptar às necessidades dos seus funcionários. Como resultado, incluíram uma nova política que codifica opções de trabalhos mais flexíveis para pais e responsáveis, para que assim, possam equilibrar o trabalho com o cuidado próprio e daqueles que são importantes. Como a situação é única para cada pessoa, foram criadas três opções: flexibilidade ao longo do dia, redistribuição das horas de trabalho e mudanças de turno. Além disso, foram reforçados os apoios à saúde mental, oferecendo aos funcionários uma bolsa de home office e cancelaram o ciclo de revisão de desempenho do meio do ano para garantir que as revisões não fossem afetadas negativamente enquanto as pessoas se ajustavam a um ambiente de trabalho remoto.</p>

### 2.1 Normas Culturais do Uber

Segundo site oficial da Uber, eles procuram seguir as seguintes normas Culturais:

* **Construímos globalmente, vivemos localmente.** Aproveitamos o poder e a escala de nossas operações globais para nos conectarmos profundamente com as cidades, comunidades, motoristas e passageiros que atendemos todos os dias.

* **Somos obcecados pelo cliente.**  Trabalhamos incansavelmente para conquistar a confiança e os negócios de nossos clientes, resolvendo seus problemas, maximizando seus ganhos ou reduzindo seus custos. Nós os surpreendemos e encantamos. Fazemos sacrifícios de curto prazo por uma vida inteira de lealdade.
* **Celebramos diferenças.**  Nós nos diferenciamos da média. Garantimos que pessoas de diversas origens se sintam bem-vindas. Encorajamos diferentes opiniões e abordagens a serem ouvidas e, então, nos reunimos e construímos.
* **Fazemos a coisa certa.**  Período.
* **Agimos como proprietários.**  Procuramos problemas e os resolvemos. Nós ajudamos uns aos outros e aqueles que são importantes para nós. Temos uma tendência para ação e responsabilidade. Terminamos o que começamos e construímos o Uber para durar. E quando cometemos erros, nós os admitimos.
* **Nós perseveramos.** Acreditamos no poder do grão. Não buscamos o caminho fácil. Procuramos os desafios mais difíceis e pressionamos. Nossa resiliência coletiva é nossa arma secreta.
* **Valorizamos as ideias acima da hierarquia.**  Acreditamos que as melhores ideias podem vir de qualquer lugar, tanto dentro como fora da nossa empresa. Nosso trabalho é buscar essas ideias, moldá-las e aprimorá-las por meio de um debate franco e levá-las do conceito à ação.
* **Fazemos grandes apostas ousadas.**  Às vezes falhamos, mas o fracasso nos torna mais inteligentes. Nós voltamos, fazemos a próxima aposta e vamos!

## 3. Tecnologias que utilizam

### 3.1 Infraestrutura e armazenamento (Infrastructure and Storage)
Funcionam em um modelo de nuvem híbrida, usando uma combinação de provedores de nuvem e vários data centers ativos. Dito isto, atualmente usam:

* Schemaless (integrado no MySQL)
* Riak
* Cassandra
* Redis
* Twemproxy

<P align="justify"> Schemaless é para armazenamento de dados de longo prazo; Já o Riak e Cassandra atendem às demandas de alta disponibilidade e baixa latência. Com o tempo, as instâncias sem esquema substituem as instâncias individuais do  MySQL  e  Postgres  , e o Cassandra substitui o Riak para velocidade e desempenho. Para armazenamento distribuído e análise de dados complexos, utilizam o Hadoop warehouse. Além disso, utilizam o Redis para cache e enfileiramento. Twemproxy fornece escalabilidade da camada de cache sem sacrificar a taxa de acertos do cache por meio de seu algoritmo de hash consistente.</p>

### 3.2  (Logging)

<P align="justify">Para registro, utilizam vários clusters Kafka e os dados são arquivados no Hadoop e/ou em um serviço da web de armazenamento de arquivo antes de expirar do Kafka. Esses dados também são ingeridos em tempo real por diversos serviços e indexados em uma pilha ELK para pesquisa e visualizações (ELK significa ElasticSearch , Logstash e Kibana).</p>

### 3.3 Provisionamento de aplicativos (App Provisioning)

<P align="justify">Utilizam contêineres Docker no Mesos para executar nossos microsserviços com configurações consistentes de forma escalável, com a ajuda do Aurora para serviços de longa duração e cron jobs.</p>

### 3.4 Desenvolvimento e implantação (Development and Deploy)

Para o processo de desenvolvimento e implementação, eles utilizam:

* Phabricaton
* OpenGrock
* Jenkins
* Packer
* Vagrant
* Unison
* uSAM
* Clustor
* Puppet
* uBlame
* Whoder
* Sphinx


<P align="justify">O Phabricator que capacita várias operações internas, desde a revisão do código até a documentação e a automação do processo. Pesquisam seus código no OpenGrok. Para os projetos de código aberto da Uber, desenvolveram de forma aberta utilizando o GitHub para rastreamento de problemas e revisões de código. Ademais, Construíram o próprio sistema de implantação interno para gerenciar compilações. O Jenkins faz integração contínua. Também combinam o Packer , Vagrant , Boto e Unison  para criar ferramentas de construção, gerenciamento e desenvolvimento em máquinas virtuais. uSAM O Clusto para gerenciamento de estoque em desenvolvimento. O Puppet gerencia a configuração do sistema.</p>

<P align="justify">Para descoberta de informações, criaram o uBlame (um aceno para git-blame ) para rastrear qual equipe possui um serviço específico, e Whober para pesquisar nomes, rostos, informações de contato e estrutura organizacional. Utilizam um site de documentação interno que cria documentos automaticamente a partir de repositórios usando o Sphinx. Um serviço de alerta empresarial alerta os engenheiros de plantão para manter os sistemas funcionando. A maioria dos desenvolvedores executa OSX em seus laptops, e a maioria de suas instâncias de produção executa Linux com Debian Jessie.</p>


### 3.5 Linguagens (Languages)

Nos níveis mais baixos, os engenheiros do Uber escrevem principalmente em

* Python
* Node.js
* Go
* Java 

<P align="justify">Começaram com duas linguagens principais: Node.js para a equipe do Marketplace e Python para todos os outros. Posteriormente, adotaram o Go e Java por motivos de alto desempenho. Utilizam o Java para tirar proveito do ecossistema de código aberto e, pelo fato de se integrar a tecnologias externas, como Hadoop e outras ferramentas analíticas. Já o Go os proporciona eficiência, simplicidade e velocidade de execução.</p>
<P align="justify">Retiraram e substituíram o código Python mais antigo à medida que dividiam a base do código original em microsserviços. Um modelo de programação assíncrona consegue oferecer melhor rendimento. Utilizam o Tornado com Python, mas o suporte nativo do Go para simultaneidade é ideal para a maioria dos serviços de desempenho crítico. Além disso, escrevem ferramentas em C e C ++ quando necessário (como para código de alta eficiência e alta velocidade no nível do sistema). Contudo, na maioria das vezes, não trabalham com elas.</p>

### 3.6 Testes (Testing)

Para garantir que os serviços possam atender às demandas do ambiente de produção, desenvolveram duas ferramentas internas:

* Hailstorm
* uDestroy 

<P align="justify">O Hailstorm conduz testes de integração e simula carga de pico fora dos horários de pico, enquanto uDestroy intencionalmente quebra as coisas para que possamos melhorar no tratamento de falhas inesperadas.</p>

### 3.7 Confiabilidade (Reliability)

<P align="justify">Os engenheiros que escrevem serviços de back-end são responsáveis ​​por suas operações. Caso escrevam algum código que falha na produção, eles são avisados, pois utilizam o alerta Nagios para monitoramento, vinculado a um sistema de alerta para notificações.</p>

### 3.8 Observabilidade (Observability)

<P align="justify">Observabilidade significa garantir que o Uber como um todo, e suas diferentes partes, estejam saudáveis. Desenvolvido principalmente por seu escritório na cidade de Nova York, um conjunto de sistemas atua como olhos, ouvidos e sistema imunológico da Uber Engineering em todo o mundo. Sendo essas ferramentas:

#### 3.8.1 Telemetria (Telemetry)

<P align="justify">Desenvolveram o M3 em Go para coletar e armazenar métricas de todas as partes da Uber Engineering (cada servidor, serviço de host e parte do código). Depois de coletar os dados, procuram tendências. Também constroem painéis e gráficos modificando o Grafana para contextualizar as informações de forma mais expressiva. </p>

#### 3.8.2 Detecção de anomalia (Anomaly Detection)

<P align="justify">Argos, é a ferramenta interna de detecção de anomalias, onde examina as métricas recebidas e as compara a modelos preditivos baseados em dados históricos para determinar se os dados atuais estão dentro dos limites esperados.</p>

#### 3.8.3 Atuando em métricas (Acting on Metrics)

Para a atuação em métricas eles utilizam:

* μMonitor 
* Storm 
* Spark 

<P align="justify">A ferramenta μMonitor do Uber permite que os engenheiros vejam essas informações e limites (seja estático ou limite inteligente de Argos) e tomem medidas sobre isso. já o Storm e o Spark transformam fluxos de dados em métricas de negócios úteis. Ademais, utilizam JavaScript ( ES5 e ES6 ) e React para construir produtos de dados como as ferramentas principais. Também usam todos os padrões da web para gráficos em seus componentes de visualização: SVG, Canvas 2D e WebGL. Também desenvolveram estruturas para visualização que outras tecnologias, como R e Shiny e Python, podem acessar os seus componentes de gráficos.</p>

### 3.9 Mapeamento (Mapping)

<P align="justify">As equipes de mapas do Uber priorizam os conjuntos de dados, algoritmos e ferramentas em torno dos dados do mapa, exibição, roteamento e sistemas para coletar e recomendar endereços e locais. O Map Services é executado principalmente em uma pilha baseada em Java.</p>


## Referências

Estado de Minas. **Uber tem 40 vagas para atuar em diferentes áreas do centro de tecnologia**; Disponível em: <https://www.em.com.br/app/noticia/emprego/2021/03/16/interna_emprego,1247276/uber-tem-40-vagas-para-atuar-em-diferentes-areas-do-centro-de-tecnologia.shtml>

Uber. **Cultura e pertencimento**; Disponível em: <https://www.uber.com/br/pt-br/about/diversity/>

Uber. **Uber’s new cultural norms**; Disponível em: <https://www.uber.com/newsroom/ubers-new-cultural-norms/>

Uber. **The Uber Engineering Tech Stack, Part I: The Foundation**; Disponível em: <https://eng.uber.com/tech-stack-part-one-foundation/>
