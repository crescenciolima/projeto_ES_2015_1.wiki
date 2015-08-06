### RESUMO
O objetivo deste manual é descrever detalhadamente cada recurso da ferramenta Eng  a qual irá auxiliar no processo de TDA (Tomadas de Decisões Arquiteturais).


Palavras-chave: Decisões Arquiteturais, Engenharia de Software, Auxiliar, Ferramenta.

***

### LISTA DE FIGURAS
Figura 1 - Tela de Login e Senha................................................8<br/>
Figura 2 - Tela Inicial...................................................................9<br/>
Figura 3 - Grupo.........................................................................10<br/>
Figura 4 - Adicionar Grupo.........................................................11<br/>
Figura 5 - Usuários.....................................................................12<br/>
Figura 6 - Adicionar Usuário.......................................................13<br/>
Figura 7 - Decisões.....................................................................14<br/>
Figura 8 - Adicionar Decisão Parte 1..........................................15<br/>
Figura 10 - Padrões.....................................................................18<br/>
Figura 11 - Adicionar Padrão Parte 1..........................................19<br/>
Figura 12 - Adicionar Padrão Parte 2..........................................20<br/>
Figura 13 - Tipos de Decisões.....................................................21<br/>
Figura 14 - Adicionar Tipo de Decisão........................................22<br/>
Figura 15 Tipo de Padrões..........................................................23<br/>
Figura 16 - Adicionar Tipo de Padrão..........................................24<br/>
Figura 17 - Acesso ao Sistema pelo Usuário..............................25<br/>
Figura 18 - Tela de Pesquisa......................................................26<br/>
Figura 19 - Resultado da Pesquisa.............................................27<br/>
Figura 20 - Detalhes da Pesquisa...............................................28<br/>
Figura 21 - Histórico....................................................................29<br/>

***

### SUMÁRIO
1. INTRODUÇÃO.......................................................................6<br/>
 1.1 Do que se trata a "Eng"?..................................................6<br/>
 1.2 Levantamento Da “Eng”...................................................6<br/>
2. PROTÓTIPOS E FUNCIONALIDADES DO SOFTWARE......7<br/>

***

### 1. INTRODUÇÃO
Eng é uma ferramenta que auxilia no processo de TDA (Tomadas de Decisões Arquiteturais).

_1.1 Do que se trata a Eng?_

A Eng irá auxiliar no processo de tomadas de decisões arquiteturais.

Ela descreve parte do design, onde essa descrição pode: ditar a existência ou inexistência de partes do sistema, especificar propriedades que, durante a construção, partes do sistema devem satisfazer, ou citar técnicas que devem ser seguidas durante a construção de partes do sistema. 

_1.2 Levantamento da “Eng”_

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

### 2. PROTÓTIPOS E FUNCIONALIDADES DO SOFTWARE
####* **Login e Senha**

A Figura 1 mostra a tela inicial do sistema. Para ter acesso ao mesmo é necessário informar o login e senha correspondente. O login pode ser de usuário comum ou de administrador.

<img src="http://s13.postimg.org/9qomnpkuv/image.png" width="450" height="400">

**Username:** Nesse campo você deve informar o seu login.<br/>
**Senha:** Nesse campo deve ser informado a senha.

#### * **Tela Inicial**

A Figura 2 apresenta a tela com todas as funcionalidades do sistema. Ao selecionar uma opção dessa tela, será direcionado para outra tela específica da funcionalidade selecionada.

<img src="http://s9.postimg.org/bmry6pvhr/image.png" width="450" height="400">

**Grupos:** Nessa opção é chamada a tela para adicionar ou modificar um grupo.<br/>
**Users:** Nessa opção é chamada a tela para adicionar ou modificar um usuário.<br/>
**Decisões:** Nessa opção é chamada a tela para adicionar ou modificar uma decisão.<br/>
**Padrões:** Nessa opção é chamada a tela para adicionar ou modificar um padrão.<br/>
**Tipos de decisões:** Nessa opção é chamada a tela para adicionar ou modificar um tipo de decisão.<br/>
**Tipos de padrões:** Nessa opção é chamada a tela para adicionar ou modificar um tipo de padrão.<br/>

####* **Grupos**

A Figura 3 traz a tela que possui as funcionalidades dos grupos.

<img src="http://s23.postimg.org/n2ll7b0zf/image.png" width="450" height="400">

**Adicionar grupo:** Nessa opção é chamada uma tela para inserir um novo grupo.<br/>
**Campo de busca:** Nesse campo deve ser inserido o que deseja buscar, e selecionar submit.<br/>
**Ação:** Nesse combo box é possível selecionar o que se desejar fazer com os grupos existentes. Por exemplo: Remover os Grupos Selecionados.<br/>

####* **Adicionar Grupos**

A Figura 4 representa a tela com todas as funcionalidades de adicionar um Grupo.

<img src="http://s16.postimg.org/xkx1rff0l/image.png" width="450" height="400">

**Nome:** Nesse campo, deve-se digitar o nome do grupo.<br/>
**Permissões disponíveis:** Seleciona a permissão desejada.<br/>
**Escolher todos:** Escolhe todas as permissões.<br/>
**Remover todos:** Remove todas as permissões.<br/>
**Salvar e adicionar outro (a):** Salva o grupo e adiciona um outro.<br/>
**Salvar e continuar editando:** Salva e continua inserindo permissões.<br/>

####* **Usuário**
A Figura 5 traz a tela que possui as funcionalidades dos usuários.

<img src="http://s11.postimg.org/l49i40zvn/image.png" width="450" height="400">

**Adicionar user:** Nessa opção é chamada uma tela para inserir um novo usuário.<br/>
**Campo de busca:** Nesse campo deve ser inserido o que deseja buscar, e selecionar submit.<br/>
**Ação:** Nesse combo box é possível selecionar o que se desejar fazer com os usuários existentes. Por exemplo: Remover os Usuários Selecionados.<br/>

####* **Adicionar Usuário**

A Figura 6 mostra a tela com as funcionalidades de adicionar o grupo.

<img src="http://s17.postimg.org/f3i3x7ocf/image.png" width="450" height="400">

**Nome:** Nesse campo, deve-se digitar o nome do usuário.<br/>
**Senha:** Insere a senha do usuário a ser cadastrado.<br/>
**Confirmação de senha:** Insere novamente a senha do usuário.<br/>
**Salvar e adicionar outro:** Salva o usuário e adiciona um outro.<br/>
**Salvar e continuar editando:** Salva e continua inserindo usuários.<br/>

####* **Decisões**

A Figura 7 informa as funcionalidades das decisões.

<img src="http://s4.postimg.org/zdn08b98d/image.png" width="450" height="400">

**Adicionar Decisão:** Nessa opção é chamada uma tela para inserir uma nova decisão.<br/>
**Campo de busca:** Nesse campo deve ser inserido o que deseja buscar, e selecionar submit.<br/>
**Ação:** Nesse combo box é possível selecionar o que se desejar fazer com as decisões existentes. Por exemplo: Remover as Decisões Selecionadas.<br/>

####* **Adicionar Decisão**

As Figura 8 e 9 representam as telas com os campos para adicionar uma nova Decisão. 

<img src="http://s14.postimg.org/hq8a2y8f5/image.png" width="450" height="400">

<img src="http://s30.postimg.org/oe46wcn69/02_mod.jpg" width="450" height="400">

**Nome:** Nesse campo, deve-se digitar o nome da decisão.<br/>
**Descrição:** Nesse campo, deve-se adicionar uma descrição à decisão.<br/>
**Objetivo:** Nesse campo, deve-se adicionar algo que se pretende alcançar para resolver as necessidades do cliente.<br/>
**Contexto:** Nesse campo, deve-se adicionar uma relação entre o texto e a situação em que ocorre.<br/>
**Motivação:** Nesse campo, deve-se adicionar os motivos que vão impulsionar os usuários a atingirem os objetivos descritos anteriormente.<br/>
**Tipo de Decisão:** Nesse combo box é possível selecionar, o Tipo de Decisão ao qual essa nova decisão será associada.<br/>
**Escopo:** Nesse campo, deve-se registrar as preocupações transversais que abrangem grandes partes do sistema, e em decisões executivas, que devem, por exemplo, especificar quais etapas do processo de desenvolvimento devem usar tais metodologias.<br/>
**Hipótese:** Nesse campo, deve-se indicar quais as hipóteses que ajudam a dar forma à decisão.<br/>
**Restrições:** Nesse campo, deve-se especificar quaisquer restrições do ambiente que auxiliaram a dar forma à decisão. Por exemplo: padrões disponíveis.<br/>
**Alternativas:** Nesse campo, deve-se descrever brevemente as alternativas de projeto de arquitetura consideradas e por que foram rejeitadas.<br/>
**Implicações:** Nesse campo, deve-se indicar quais as consequências de projeto ao tomar a decisão. Como a resolução afeta outras questões do projeto arquitetural? A resolução irá restringir o projeto de alguma forma?<br/>
**Decisões Relacionadas:** Nessa lista, deve-se selecionar quais outras decisões documentadas estão relacionadas com a atual decisão.<br/>
**Necessidades:** Nesse campo, deve-se informar que outros requisitos estão relacionados com essa decisão.<br/>
**Notas:** Nesse campo, deve-se fazer referência a qualquer observações feitas pela equipe ou outra documentão utilizada para tomar a decisão.<br/>
**Estado:** Nesse combo box é possível selecionar em qual estado se encontra a decisão. São eles: Sugerido, Revisado, Aprovado e Rejeitado.<br/>
**Categoria:** Nesse campo, deve-se especificar a categoria de projeto que o problema e a resolução tratam. Por exemplo: projeto de dados e integração.<br/>
**Padrão utilizado:** Nessa lista, deve-se selecionar quais outros padrões documentados serão utilizados nessa decisão.<br/>
**Salvar e adicionar outro (a):** Salva a decisão e adiciona um outro.<br/>
**Salvar e continuar editando:** Salva e continua inserindo as decisões.<br/>
**Salvar:** Este botão serve para você salvar a nova Decisão.<br/>

####* **Padrões**

A Figura 10 informa as funcionalidades de padrões.

<img src="http://s17.postimg.org/g728968zj/image.png" width="450" height="400">

**Adicionar Padrão:** Este botão serve para redirecionar para uma nova tela onde é possível adicionar um Padrão.<br/>
**Ação:** Nesse combo box é possível selecionar o que se desejar fazer com os tipos de decisões existentes. Por exemplo: Remover os Padrões Selecionados.<br/>
**Salvar:** Este botão serve salvar as alterações feitas.<br/>

####* **Adicionar Padrão**

Nas Figuras 11 e 12 são apresentados os campos para adicionar um novo Padrão.

<img src="http://s14.postimg.org/tdfd0sen5/image.png" width="450" height="400">

<img src="http://s13.postimg.org/5mtzxpr3b/01_mod.jpg" width="450" height="400">

**Nome:** Nesse campo, deve-se digitar o nome do padrão.<br/>
**Aliase:** Nesse campo, deve-se adicionar um endereço de e-mail.<br/>
**Contexto:** Nesse campo, deve-se adicionar uma relação entre o texto e a situação em que ocorre.<br/>
**Problemas:** Nesse campo, deve-se adicionar os problemas de projeto da arquitetura que devem ser tratados.<br/>
**Vantagens:** Nesse campo, deve-se adicionar as vantagens de se utilizar esse padrão.<br/>
**Desvantagens:** Nesse campo, deve-se adicionar as desvantagens de se utilizar esse padrão.<br/>
**Aplicabilidade:** Nesse campo, deve-se adicionar qual a utilidade do padrão.<br/>
**Referência:** Nesse campo, deve-se adicionar alguma outra documentação utilizada na criação desse padrão.<br/>
**Padrões Relacionados:** Nessa lista, deve-se selecionar quais outros padrões documentados estão relacionados com o atual padrão.<br/>
**Tipo de Padrão:** Nesse combo box é possível selecionar, o Tipo de Padrão ao qual esse novo padrão será associado.<br/>
**Imagem – Escolher arquivo:** Esse botão direciona o usuário para imagens. Onde é possível inserir uma imagem ao Padrão.<br/>
**Salvar e adicionar outro (a):** Salva o padrão e adiciona um outro.<br/>
**Salvar e continuar editando:** Salva e continua inserindo os padrões.<br/>
**Salvar:** Este botão serve para você salvar o novo padrão.<br/>

####* **Tipos de decisões**

A Figura 13 informa as funcionalidades de tipos de decisões.

<img src="http://s2.postimg.org/ww1bswlhl/image.png" width="450" height="400">

**Adicionar Tipo de Decisão:** Este botão serve para redirecionar para uma nova tela onde é possível adicionar o nome do tipo de decisão.<br/>
**Ação:** Nesse combo box é possível selecionar o que se desejar fazer com os tipos de decisões existentes. Por exemplo: Remover os tipos de Decisões Selecionados.<br/>
**Salvar:** Este botão serve salvar as alterações feitas.<br/> 


####* **Adicionar Tipo de decisão**

A Figura 14 informa as funcionalidades de tipos de decisões.

<img src="http://s11.postimg.org/4b1vwakyr/image.png" width="450" height="400">

**Nome:** Nesse campo, deve-se digitar o nome do tipo de decisão.<br/>
**Salvar e adicionar outro (a):** Salva o tipo de decisão e adiciona um outro.<br/>
**Salvar e continuar editando:** Salva e continua inserindo os tipos de decisões.<br/> 
**Salvar:** Este botão serve para você salvar o novo tipo de decisão.<br/> 

####* **Tipo de Padrões**

A Figura 15 informa as funcionalidades de tipos de padrões adicionados.

<img src="http://s1.postimg.org/j12nm9k4f/image.png" width="450" height="400">

**Adicionar Tipo de Padrão:** Este botão serve para redirecionar para uma nova tela onde é possível adicionar o nome do tipo de padrão.<br/>
**Ação:** Nesse combo box é possível selecionar o que se desejar fazer com os tipos de padrões existentes. Por exemplo: Remover os tipos de Padrões Selecionados.<br/>
**Salvar:** Este botão serve salvar as alterações feitas.<br/>

####* **Adicionar Tipo de Padrão**

A Figura 16 mostra a tela onde é possível adicionar os tipos de padrões.

<img src="http://s13.postimg.org/afrc0balj/image.png" width="450" height="400">

**Nome:** Nesse campo, deve-se digitar o nome do tipo de padrão.<br/>
**Salvar e adicionar outro (a):** Salva o tipo de padrão e adiciona um outro.<br/>
**Salvar e continuar editando:** Salva e continua inserindo os tipos de padrões.<br/>
**Salvar:** Este botão serve para você salvar o novo tipo de padrão.<br/>

####* **Acesso do sistema pelo usuário**

A Figura 17, apresenta o sistema após o usuário realizar o login.

<img src="http://s11.postimg.org/5v77uotcz/image.png" width="450" height="400">

**Pesquisar:** Ao clicar nesse botão é possível ir para uma outra página com interface de pesquisa.<br/>

####* **Tela de Pesquisa**

Na Figura 18 é apresentado uma tela onde é possível realizar a pesquisa de um determinado item.

<img src="http://s8.postimg.org/6g7spunhx/image.png" width="450" height="400">

**Digite um termo para buscar...:** Nesse campo deve ser preenchido com o item que se deseja pesquisar.<br/>
**Decisão, Padrão, Tipo de Decisão, Tipo de Padrão:** Nesse radio deve ser escolhido um único item para especificar o tipo de item que será pesquisado.<br/>
**Pesquisar:** Ao clicar nesse botão, o sistema irá para outra página com resultado da pesquisa.<br/>

####* **Resultado da Pesquisa**

A Figura 19 mostra a tela após feita a pesquisa, aparecerá o resultado dos registros encontrados. 

<img src="http://s29.postimg.org/6nzitncpj/image.png" width="450" height="400">

**Nome:** Ao clicar no nome o sistema irá carregar outra tela com detalhes da decisão encontrada.<br/>

####* **Detalhes da Pesquisa**
Na Figura 20, é apresentada uma tela, onde é possível visualizar os detalhes de uma determinada pesquisa.

<img src="http://s14.postimg.org/8khjq4bhd/image.png" width="450" height="400">
 
**Gerar PDF:** Ao clicar nesse botão, automaticamente o sistema iniciará o download do item pesquisado em um documento em formato *pdf.
**Histórico:** Caso o usuário queira visualizar o histórico de alterações ele pode clicar nesse botão que irá para uma tela com os detalhes.

####* **Histórico**
A Figura 21, mostra a tela onde é possível visualizar detalhes do histórico de alterações dos itens cadastrados no sistema. Pode-se ver o que foi alterado e qual usuário fez as modificações.

<img src="http://s11.postimg.org/a5lvq9yg3/image.png" width="450" height="400">

####* **Sistema de Recomendação**
A Figura 22 mostra a tela de sistema de recomendação, onde o usuário faz uma pesquisa de uma decisão, padrão, tipo de padrão ou tipo de decisão. 

<img src="http://s4.postimg.org/hyq08mut9/image.jpg" width="450" height="400">

O sistema irá retornar o resultado da pesquisa. Ao clicar para ver os detalhes da determinada pesquisa, no fim da página será mostrada uma lista com algumas recomendações. 
Tais recomendações são feitas de acordo o numero de click daquele documento, e o com o tipo da pesquisa. Por exemplo, se o usuário fizer uma pesquisa de determinado padrão, serão mostrado os padrões mais visualizados, se fizer por uma decisão, será mostrado a decisão mais visualizada.