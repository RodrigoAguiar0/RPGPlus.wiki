# Métodos para desenvolvimento do projeto
O processo a ser seguido ao longo do projeto está detalhado e demonstrado através da imagem a descrição de qual método será utilizado em qual fase é descrita abaixo.

1. **Análise:** Sequencial Monitorado

1. **Projeto:** Sequencial Monitorado

1. **Construção:** Scrum 
> Sem SP1, e daily meeting à distância 1 vez por semana.

4. **Teste:** A ser definido.

----
## Processo:

[ ![](https://raw.githubusercontent.com/RodrigoAguiar0/RPGPlus/master/RPGPlus.png)
 ](https://raw.githubusercontent.com/RodrigoAguiar0/RPGPlus/master/RPGPlus.png)
>  Clique na imagem para aumentar
  
## Detalhamento do processo de desenvolvimento ##  

1. **Preencher Canvas**  
* O responsável por essa tarefa é o scrum master e a validação será feita pelo product owner do projeto. Todos os participantes do projeto participarão da atividade. Cada uma das áreas do canvas será preenchida com o suporte da ferramenta ___canvanizer.com___, definida como ferrramenta de canvas pela gerencia de configuração do projeto, conforme as boas práticas de definição de canvas como modelo de negócio. Quando todas as partes do canvas forem completadas, o product owner validará a adequação do artefato produzido e a regra de negócio definida. Caso o artefato passe pela validação, a tarefa é terminada.  
  
2. **Formular questionário**  
* Usando a ferramenta ___Google Forms___, de uso livre e simples, deve ser feito um questionário, que deverá ser posteriormente enviado para tantas pessoas quantas for possível, que façam parte do público jogador de RPG de mesa. Como demanda o uso de um questionário, será dada preferência a perguntas objetivas ou dissertativas de resposta curta. Serão recolhidas informações que possibilitem identificar o perfil do público alvo, como idade, sexo, frequencia de jogo, entre outros. Também deve ser identificado o sistema de RPG preferido pelo público questionado, para que este seja prioridade de desenvolvimento. Podem ser inseridas outras perguntas conforme seja julgado necessário.  
  
3. **Aplicar questionário**  
* Usando plataformas de redes sociais, como ___Facebook___ e ___WhatsApp___, o link para o formulário do questionário deve ser compartilhado com o máximo de pessoas possível que façam parte do público jogador de RPG de mesa.  
  
4. **Estudo de contexto**  
* Identificado o sistema preferido pelos jogadores entrevistados, os integrantes da equipe de desenvolvimento devem fazer um estudo sobre o sistema e identificar requisitos específicos desse sistema, lendo livros sobre ele e assistindo vídeos de partidas nas quais ele é usado. Além disso, caso seja encontrado algum grupo que use este sistema e que seja acessível pela equipe, este grupo também deve ser acompanhado em alguma partida.  
    
5. **Revisar Canvas**  
* O responsável por essa tarefa é o scrum master e a validação será feita pelo product owner do projeto. Todos os participantes do projeto participarão da atividade. Cada uma das áreas do canvas passará pelo processo de revisão, com o auxilio da ferramenta ___canvanizer.com___, para avaliar se os pontos definidos continuam atendendo à organização em todos os pontos de vista interessados. Quando o canvas estiver no estado em que atenda ao máximo de conformidade com os ideias da organização, a tarefa estará terminada.  
  
6. **Gerar casos de uso**  
* A partir da obtenção dos resultados da aplicação do questionário e do estudo de contexto, deve ser feita uma análise desses resultados. A partir dessa análise devem ser identificados os casos de uso, que serão modelados na ferramenta ___Astah Community___ e documentados no ___LibreOffice Writer___, com código de caso de uso, nome, atores e descrição, na qual serão incluídos pré-condições, pós-condições e cenário principal.  
  
7. **Gerar Backlog**  
* O responsável por essa tarefa é o scrum master e a validação é responsabilidade do product owner. Apenas o scrum master e o product owner participarão da atividade. Cada caso de uso se tornará um item do backlog, e o registro deverá ser feita na ferramenta definida para gerencia de desenvolvimento do projeto, o ___Trello___. Assim que o product owner validar que todas os casos de uso foram corretamente, a tarefa termina.  
  
8. **Gerar diagrama de módulos**  
* A partir dos requisitos definidos pelo estudo de contexto e geração dos casos de uso, o diagrama de módulos deve ser feito, com a ferramenta ___draw.io___. Os módulos identificados devem ser segmentos do software que sejam implementados, futuramente. O diagrama deve ser constantemente detalhado, no sentido de dividir módulos em mais módulos, até o ponto em que nenhum aspecto do software esteja muito abstrato para os desenvolvedores. Serviços externos não devem ser incluídos no diagrama de módulos, apenas interfaces que sejam desenvolvidas pela equipe para comunicação e interação com esses serviços, caso elas existam.  
  
9. **Gerar diagrama de classes**  
* Essa tarefa é responsabilidade do colaborador indicado para completar essa tarefa com a utilização da ferramenta de controle de tarefas, o ___Trello___, e quem é responsável pela validação é o scrum master juntamente com o restante da equipe scrum. Com isso, ele deve utilizar tanto o canvas quanto o diagrama de módulos gerado e modelar as classes contidas no sistema, bem como definir quais serão os padrões de design que afetam diretamente as classes das quais ele identificou a partir do diagrama de módulos, utilizando a ferramenta ___Astah Community____. Caso os diagramas sejam validados pelos responsáveis pela validação, a tarefa estará completa.  
  
10. **Modelar banco de dados**  
* Com base em uma análise dos casos de uso gerados e requisitos obtidos do estudo de contexto, além do diagrama de classe, deve ser feito o modelo conceitual do banco de dados pela ferramenta ___MySQL Workbench___. A partir desse modelo conceitual, o modelo lógico pode ser automaticamente gerado, bem como os scripts para geração do modelo físico, usando a ferramenta mencionada.  
  
11. **Prototipar telas**
* As telas serão prototificadas utilizando o ___Pencil___, uma ferramenta open-source popular para criação de mockups. Aqui são abstraídas as ideias da equipe de como o produto final aparentará, e através da ferramenta são construídos desenhos que representam as telas do sistema. Tem como objetivo criar um protótipo para validação do visual. 

12. **Validar protótipos**  
* As telas serão validadas através de ___Formulários do Google___, uma forma prática e fácil de divulgar uma pesquisa além de fornecer um feedback de fácil entendimento. Uma vez que as telas foram criadas é necessário sua validação com o público alvo da aplicação, para isso um formulário será criado e com base nas suas respostas as telas podem ou não sofrer refatoração. 

13. **Configurar infraestrutura de construção**
* Algumas funcionalidades do projeto necessitam de configuração prévia para seu correto funcionamento como o ___Gulp___, ___Package JSON___, ___Electron___, ___Npm___. Algumas ferramentas utilizadas fazem a build e integração de diferentes partes do projeto, para o seu correto funcionamento é necessário configurar um arquivo contendo suas dependências e ações. Assim a configuração e deploy do projeto é facilitado. 
  
14. **Realizar Sprint Planning**
* Para definir a importância do que será realizado ao longo da sprint será utilizado o ___PlanningPoker___, uma ferramenta que permite quantificar as tarefas. O planejamento da sprint é realizado através de um brainstorm da equipe decidindo quais as funções mais importantes para aquele ciclo, uma vez definidas as funções é necessário quantificar a dificuldade e importância de cada uma e para tal a ferramenta será utilizada.
  
15. **Realizar Sprint**  
* Para acompanhamento e realização das sprint será utilizada a ferramente ___Trello___, uma ferramenta web gratuita  que permite a criação e acompanhamento de tarefas para a equipe inteira.Com base no framework Scrum são definidos ciclos de iterações para evoluir ao longo do projeto e poder lidar com as mudanças mais facilmente a equipe decidiu que as sprints terão duração de 2 semanas, de forma a se adequar ao cronograma de todos e ainda assim conseguir desenvolver um produto ao final de cada iteração.
  
16. **Realizar Daily Meeting**
* Para a realização do daily será utilizado o ___WhatsApp___, um aplicativo de mensagem que todo mundo conhece e usa. A equipe decidiu por não realizar a daily diariamente, principalmente por falta de tempo dos integrantes, então de maneira adaptada será realizada uma vez por semana através de mensagens de áudio e/ou conferências.
  
17. **Realizar retrospectiva**
* A fim de aprender com as iterações e evoluir ao longo do projeto será utilizado o gráfico de Burndown, disponibilizado através de ___integração com o Trello___. O framework Scrum foca na evolução da equipe ao longo do projeto e para evoluir é necessário aprender, o gráfico é bem sucinto em relação as suas informações que demonstram o quanto foi feito naquela sprint e assim é possível aprender.

18. **Criação dos casos de testes  ( Estruturais )**
* A criação dos casos de testes foi escolhido pela equipe a fim tentar percorrer todos os caminhos possíveis com os dados inseridos, possuindo como objetivo chegar em saídas esperadas pelo programa. Usaremos o **_SonarQube_** como ferramenta base para toda a parte de testes do projeto, nessa parte a usaremos como um auxiliar na criação dos casos de teste

19. **Teste de unidade**
* Por definição o teste de unidade focaliza o esforço de verificação  na menor unidade de projeto de software, então até mesmo antes de começarmos a codificação e continuaremos assim que ele começar a ser gerado. Por definição para a criação dos testes será dos modulos mais críticos ou complexos e iremos ate os casos mais simples, o porque disso é que poderemos não ter recursos para realizar tais casos.

20. **Aplicação dos testes de unidade**
* A complexidade relativa dos testes e os erros que se revelam a partir do teste de unidade são limitados aos escopo restrito estabelecido para cada teste de unidade. A utilização da ferramenta **_SonarQube_** dará o apoio necessário para a automatização da realização desta atividade de teste.

21. **Aplicação dos testes estruturais**
* A aplicação dos casos de testes estruturais será realizada principalmente com o uso de dados na entrada que consigam disparar todos os caminhos possíveis . Para cada um desses casos tenha a saída esperada no programa , para o auxilio dessa atividade será utilizada a ferramenta **_SonarQube_**.
  
22. **Finalizar Build**  
* O responsável por essa tarefa é o scrum master e a validação é responsabilidade do product owner. O scrum master deve adquirir o código fonte com a última versão passada pelos testes através da ferramenta ___GitHub___ de controle de versão. Com isso, ele deve gerar o instalador do projeto através da ferramenta ___Electron___ e o product owner deve testar o correto funcionamento tanto do instalador quanto do software instalado. Caso o nível de conformidade do artefato atinja o esperado pelo product owner, a tarefa está finalizada.  