### Introdução

Segundo MAIA a análise de impacto de mudanças é o processo que permite identificar as consequências da alteração no programa. A partir disso, as propostas de alterações são enviadas ao analista, responsável por identificar o impacto porque conhece a arquitetura do sistema e pode identificar as alterações necessárias para realizar a mudança proposta. Após o levantamento dos impactos, é aferido o possível esforço para o alcanço dos objetivos. Posteriormente é possível que novos impactos sejam encontrados, representando que a estimativa não estava de acordo com a realidade. (MAIA,2009)

Dessa forma, foi avaliado o que as novas recomendações para o projeto implicariam e o seu grau de dificuldade.
<br/><br/>

### Análise de impacto
A equipe Sirius ao avaliar os impactos no projeto chegou aos seguintes resultados:
<br/>
<br/>
* **FAZER A INTEGRAÇÃO DO APÊNDICE A (PROJETO - CANARY =  ModeloArquitetura - SRUS):**<br/>
Com base na existência da funcionalidade referente ao apêndice A em comum entre a equipe SIRIUS e CANARY, se faz necessária à escolha de um que se enquadre aos requisitos do projeto. Essa alteração é considerada como um alto impacto para as classes alteradas. O custo de impacto está na adequação das funcionalidades do Apêndice A da CANARY no módulo SIRIUS nas entidades afetadas. <br/>
* **SUBSTITURIR OS CAMPOS DE DESCRIÇÃO (TABELA InformacaoArquitetural):**<br/>
A descrição, segundo as informações do material de apoio, é apenas informar o cenário ou determinada fase em que essas informações coletadas. Proporcionando assim um baixo impacto para as classes que serão modificadas. O custo do impacto fica sendo a alteração do campo de descrição para que possa lidar com dados específicos para a descrição. <br/>
* **APROVEITAR A CLASSE AtributosDeQualidade da CANARY:**<br/>
A classe da equipe CANARY está melhor estruturada porque já contém os atributos definidos. Sendo assim, se faz necessário implementar esses atributos numa classe da equipe SIRIUS. Esta alteração de impacto mediano, custará a adequação da forma de atributos de qualidade e atualização da classe impactada.<br/>

*_Obs.: Para todas essas alterações é necessário uma nova bateria de testes._*


<br/>
Na figura abaixo pode-se  ver detalhadamente parte do estudo do impacto:
<img src="https://scontent-gru1-1.xx.fbcdn.net/hphotos-xtp1/v/t1.0-9/11846651_866984426713664_2257912235675418831_n.jpg?oh=063c9455c7ce90008bb30a2a4f18395f&oe=5655AAEF">


<br/>
**Referências**

HATTORI, L.P., **Análise Probabilística de Impacto de Mudanças Baseada em Históricos de Mudanças de Software.** Fevereiro de 2008. 132p. Dissertação - Universidade Federal de Campina Grande. Campina Grande - PB. Disponível em: <http://docs.computacao.ufcg.edu.br/posgraduacao/dissertacoes/2008/Dissertacao_LilePalmaHattori.pdf>

MAIA, M. C. O., **Técnica Híbrida de Análise de Impacto para
Sistemas Orientados a Objetos.**17/08/2009. 87p. Dissertação - Universidade Federal de Campina Grande. Campina Grande - PB. Disponível em:
<http://docs.computacao.ufcg.edu.br/posgraduacao/dissertacoes/2009/Dissertacao_MirnaCarelliOliveiraMaia.pdf>
