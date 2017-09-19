# Métodos para desenvolvimento do projeto
O processo a ser seguido ao longo do projeto está detalhado e demonstrado através da imagem a descrição de qual método será utilizado em qual fase é descrita abaixo.

1. **Análise:** Sequencial Monitorado

1. **Projeto:** Sequencial Monitorado

1. **Construção:** Scrum 
> Sem SP1, e daily meeting à distância 1 vez por semana.

4. **Teste:** A ser definido.

----
## Processo:

[ ![](http://ap.imagensbrasil.org/images/2017/09/11/RPGPlus.png)
 ](http://ap.imagensbrasil.org/images/2017/09/11/RPGPlus.png)
>  Clique na imagem para aumentar
  
## Detalhamento do processo de desenvolvimento ##  

1. Preencher Canvas  
  
2. Formular questionário  
  
3. Aplicar questionário  
  
4. Estudo de contexto  
  
5. Análise de resultados  
  
6. Revisar Canvas  
  
7. Gerar casos de uso  
  
8. Gerar Backlog  
  
9. Gerar diagrama de módulos  
  
10. Gerar diagrama de classes  
  
11. Modelar banco de dados  
  
12. **Prototipar telas**
* As telas serão prototificadas utilizando o ___Pencil___, uma ferramenta open-source popular para criação de mockups. Aqui são abstraídas as ideias da equipe de como o produto final aparentará, e através da ferramenta são construídos desenhos que representam as telas do sistema. Tem como objetivo criar um protótipo para validação do visual. 

13. **Validar protótipos**  
* As telas serão validadas através de ___Formulários do Google___, uma forma prática e fácil de divulgar uma pesquisa além de fornecer um feedback de fácil entendimento. Uma vez que as telas foram criadas é necessário sua validação com o público alvo da aplicação, para isso um formulário será criado e com base nas suas respostas as telas podem ou não sofrer refatoração. 

14. **Configurar infraestrutura de construção**
* Algumas funcionalidades do projeto necessitam de configuração prévia para seu correto funcionamento como o ___Gulp___, ___Package JSON___, ___Electron___, ___Npm___. Algumas ferramentas utilizadas fazem a build e integração de diferentes partes do projeto, para o seu correto funcionamento é necessário configurar um arquivo contendo suas dependências e ações. Assim a configuração e deploy do projeto é facilitado. 
  
15. **Realizar Sprint Planning**
* Para definir a importância do que será realizado ao longo da sprint será utilizado o ___PlanningPoker___, uma ferramenta que permite quantificar as tarefas. O planejamento da sprint é realizado através de um brainstorm da equipe decidindo quais as funções mais importantes para aquele ciclo, uma vez definidas as funções é necessário quantificar a dificuldade e importância de cada uma e para tal a ferramenta será utilizada.
  
16. **Realizar Sprint**
Para acompanhamento e realização das sprint será utilizada a ferramente ___Trello___, uma ferramenta web gratuita  que permite a criação e acompanhamento de tarefas para a equipe inteira.Com base no framework Scrum são definidos ciclos de iterações para evoluir ao longo do projeto e poder lidar com as mudanças mais facilmente a equipe decidiu que as sprints terão duração de 2 semanas, de forma a se adequar ao cronograma de todos e ainda assim conseguir desenvolver um produto ao final de cada iteração.
  
17. **Realizar Daily Meeting**
* Para a realização do daily será utilizado o ___WhatsApp___, um aplicativo de mensagem que todo mundo conhece e usa. A equipe decidiu por não realizar a daily diariamente, principalmente por falta de tempo dos integrantes, então de maneira adaptada será realizada uma vez por semana através de mensagens de áudio e/ou conferências.
  
18. **Realizar retrospectiva**
* A fim de aprender com as iterações e evoluir ao longo do projeto será utilizado o gráfico de Burndown, disponibilizado através de ___integração com o Trello___. O framework Scrum foca na evolução da equipe ao longo do projeto e para evoluir é necessário aprender, o gráfico é bem sucinto em relação as suas informações que demonstram o quanto foi feito naquela sprint e assim é possível aprender.

19. **Criação dos casos de testes  ( Estruturais )**
* A criação dos casos de testes foi escolhido pela equipe a fim tentar percorrer todos os caminhos possíveis com os dados inseridos, possuindo como objetivo chegar em saídas esperadas pelo programa. Usaremos o **_SonarQube_** como ferramenta base para toda a parte de testes do projeto, nessa parte a usaremos como um auxiliar na criação dos casos de teste

20. **Teste de unidade**
* Por definição o teste de unidade focaliza o esforço de verificação  na menor unidade de projeto de software, então até mesmo antes de começarmos a codificação e continuaremos assim que ele começar a ser gerado. Por definição para a criação dos testes será dos modulos mais críticos ou complexos e iremos ate os casos mais simples, o porque disso é que poderemos não ter recursos para realizar tais casos.

21. **Aplicação dos testes de unidade**
* A complexidade relativa dos testes e os erros que se revelam a partir do teste de unidade são limitados aos escopo restrito estabelecido para cada teste de unidade. A utilização da ferramenta **_SonarQube_** dará o apoio necessário para a automatização da realização desta atividade de teste.

22. **Aplicação dos testes estruturais**
* A aplicação dos casos de testes estruturais será realizada principalmente com o uso de dados na entrada que consigam disparar todos os caminhos possíveis . Para cada um desses casos tenha a saída esperada no programa , para o auxilio dessa atividade será utilizada a ferramenta **_SonarQube_**.
  
23. Finalizar Build  
