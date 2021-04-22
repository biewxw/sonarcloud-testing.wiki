**# SonarClound**

* **### SonarClound**
O SonarClound é um serviço em nuvem, disponibilizado pela SonarSource e baseado no SonarQube, que se trata de uma plataforma open source, utilizada para inspecionar, de modo contínuo, a qualidade do código, a fim de detectar erros e vulnerabilidades.

* **### Como funciona?**
O Sonar lê as métricas do código da aplicação, enviadas para o serviço, organiza um painel que expõe as métricas deste código , através de um mínimo aceitável (Quality Gates) e a partir disso informa possíveis inconsistências, “code smells” e outras variáveis.

* **### Como utilizar?**
1. O primeiro passo é habilitar o plugin do SonarClound no serviço do Bitbucket;
2. Após habilitar, um tela de configurações, do SonarClound, será apresentada, solicitando que continue a configuração de integração dos serviços;
3. Com o plugin habilitado e configurado já será possível importar u projeto do BitBucket para o Sonar. Para importar: Botão + (mais) > Analyze new project > Setup manually > Preencha as informações > Botão Set Up;
4. Com o BitBucket e o Sonar configurados é só acessar a página de seu repositório e configurar o projeto no Sonar.

* **### Métricas**
…………………………………………………….
…………………………………………………….
…………………………………………………….
…………………………………………………….

* **### Integração e Análise**
Com a integração do Sonar e Bitbucket funcional, será necessário que a cada alteração sejam enviadas as métricas ao Sonar. O Bitbucket disponibiliza de um plugin chamado Pipeline, onde através dele podemos configurar uma integração contínua, para enviar essas métricas de modo automático, ao Sonar, toda vez que um novo código é inserido no repositório. 
Outra funcionalidade importante, dentro dessa integração, é a análise automática de Pull Request. Toda vez que seu Quality Gate não é atendido o Sonar gera um build com falha no seu repositório, sendo possível bloquear merge que esteja incluindo inconsistências (bugs) ou que esteja fora do padrão de qualidade.

* **### Demonstração do Projeto**


**Alunos:** Daniela Marioti, Gabriel de Oliveira e Willian Zanol

