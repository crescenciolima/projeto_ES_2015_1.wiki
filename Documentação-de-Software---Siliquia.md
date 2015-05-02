### RESUMO
O objetivo deste manual é descrever detalhadamente cada recurso da ferramenta Eng  a qual irá auxiliar no processo de TDA (Tomadas de Decisões Arquiteturais).


Palavras-chave: Decisões Arquiteturais, Engenharia de Software, Auxiliar, Ferramenta.

***

### LISTA DE FIGURAS
#####Figura 1 - Tela de Login e Senha...............................................8
#####Figura 2 - Tela Inicial...................................................................9
#####Figura 3 - Grupo.........................................................................10
#####Figura 4 - Adicionar Grupo........................................................11
#####Figura 5 - Usuários.....................................................................12
#####Figura 6 - Adicionar Usuário......................................................13
#####Figura 7 - Decisões.....................................................................14
#####Figura 8 - Adicionar Decisão Parte 1.........................................15
#####Figura 9 - Adicionar Decisão Parte 2.........................................16
#####Figura 10 - Padrões.....................................................................18
#####Figura 11 - Adicionar Padrão Parte 1.........................................19
#####Figura 12 - Adicionar Padrão Parte 2.........................................20
#####Figura 13 - Tipos de Decisões.....................................................21
#####Figura 14 - Adicionar Tipo de Decisão.......................................22
#####Figura 15 Tipo de Padrões...........................................................23
#####Figura 16 - Adicionar Tipo de Padrão.........................................24
#####Figura 17 - Acesso ao Sistema pelo Usuário..............................25
#####Figura 18 - Tela de Pesquisa........................................................26
#####Figura 19 - Resultado da Pesquisa..............................................27
#####Figura 20 - Detalhes da Pesquisa................................................28
#####Figura 21 - Histórico......................................................................29

***

### SUMÁRIO
#####1. INTRODUÇÃO..............................................................................6
######1.1 DO QUE SE TRATA A ENG?.....................................................6
######1.2 Levantamento Da “Eng”...........................................................6
#####2. PROTÓTIPOS E FUNCIONALIDADES DO SOFTWARE............7

***

### INTRODUÇÃO
Eng é uma ferramenta que auxilia no processo de TDA (Tomadas de Decisões Arquiteturais).

#####1.1 Do que se trata a Eng?
A Eng irá auxiliar no processo de tomadas de decisões arquiteturais.

Ela descreve parte do design, onde essa descrição pode: ditar a existência ou inexistência de partes do sistema, especificar propriedades que, durante a construção, partes do sistema devem satisfazer, ou citar técnicas que devem ser seguidas durante a construção de partes do sistema. 

#####1.2 Levantamento da “Eng”
Abaixo, seguem os requisitos do sistema:

O sistema deve permitir cadastro dos tipos de decisões arquiteturais: Deve ser armazenado o nome, o id, e a classificação das Decisões arquiteturais existenciais (e não-existenciais), Decisões arquiteturais de propriedades, e Decisões arquiteturais executiva. 

O sistema deve permitir o cadastro de padrões arquiteturais: Seja armazenado nome do padrão, aliase (nome alternativo), contexto, problema, vantagens, desvantagens, aplicabilidade, tipo, padrões relacionados, referência e imagem. 

O sistema deve permitir o gerenciamento das decisões arquiteturais: O CRUD seja realizada pela view admin.

O sistema deve permitir cadastro de usuário: Seja armazenado login e senha do usuário para que o mesmo possa gerenciar as decisões arquiteturais. 

O sistema deve possuir sistema de recomendação: Seja possível estabelecer recomendação baseada na quantidade de visualizações.

O sistema deve possuir um campo de busca: Seja possível aos usuários sem privilégios de administrador, pesquisar as decisões cadastradas.

O sistema deve permitir a geração de PDF: Seja possível ao usuário realizar o download do arquivo.

O sistema deve armazenar histórico de alteração: Seja possível resgatar status anteriores das documentações por meio de um link. Devendo manter uma marca de tempo, o autor da modificação e um resumo da modificação.

Sistema deve permitir a mudança do estado atual da decisão arquitetura: Opções pré-estabelecidas entre (Sugerida, Revisada, Aprovada e Rejeitada).

Sistema deve permitir o cadastro dos atributos das decisões arquiteturais: Código Identificador, Descrição, Objetivos, Motivação, Tipo de Decisão, Escopo, Hipóteses, Restrições, Alternativas, Implicações, Decisões Relacionadas, Necessidades Relacionadas, Notas, Históricos, Estado Atual, Categorias e Padrão Utilizado.

Sistema deve permitir a inclusão de imagem ao padrão: Seja possível incluir diagramas UML por exemplo. 

