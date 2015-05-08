Teste de Usabilidade 2
Testador: Allexandre Sampaio
Projeto Testado: Aplicação Sirius

Apresentação

Esse documento tem por objetivo apresentar e analisar os resultados do SEGUNDO teste de usabilidade do projeto da equipe Sirius. Vale ressaltar que serão testadas as funcionalidades do sistema, focando principalmente na inserção, consulta e exclusão, levando em consideração a experiência do usuário, a consistência da interface e o layout.

Funcionalidades

Funcionalidade
Avaliação
Apresentacao dos modulos
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Apresentacoes 
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Importação de arquivo funciona.
Diretrizes
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Modelos de Arquitetura 
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Modelos de Arquitetura Avaliacao 
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa (testando o modelo que veio no commit, ao fazer um modelo local, deu o erro 01 listado abaixo desta tabela).
Sistema de recomendação funciona ao abrir um documento (testando o modelo que veio no commit, ao fazer um modelo local, deu o erro 01 listado abaixo desta tabela).
Importação de arquivo funciona.
Não há tratamento de erro para campos em branco na adição de um novo modelo.
Modulos Catalog 
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Importação de arquivo funciona.
Em algumas visualizações de documento, dá erro e não consegue abrir. Não pude identificar qual o erro, que está listado abaixo como erro 02.
Visoes Atuais Comportamentais 
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Visoes Comportamentais 
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
Importação de arquivo funciona.
Visoes de Implementacao
Funciona.
Consultas disponíveis.
Excluir funcionou.
Geração de .pdf funcionando a partir da pesquisa.
Sistema de recomendação funciona ao abrir um documento.
	
Erro 01: 
Page not found (404)
Request Method:	GET
Request URL:	http://127.0.0.1:8000/visualizar_documento2/5/
No ModuloCatalog matches the given query.
You're seeing this error because you have DEBUG = True in your Django settings file. Change that to False, and Django will display a standard 404 page.

Erro 02:
ValueError at /visualizar_documento/7/
The 'digrama_modulo' attribute has no file associated with it.
Request Method:	GET
Request URL:	http://127.0.0.1:8000/visualizar_documento/7/
Exception Type:	ValueError
Exception Value:	The 'digrama_modulo' attribute has no file associated with it.
Exception Location:	C:\Python27\lib\site-packages\django\db\models\fields\files.py in _require_file, line 41


Layout

Os layouts foram úteis. Talvez a omissão de alguns itens que possam causar confusão na tela inicial seja necessária. 
Ex.: o usuário poderá mesmo incluir todos os itens mostrados na tela inicial mesmo quando não estiver criando um projeto? Se sim, tudo ok.
Padrão de cores e disposição de itens agradável.

Consistência da Interface

A tela inicial apresentada difere do mockup do manual;
Os nomes dos links na tela inicial estão sem acentuação;
O botão de “pesquisar” na tela de Modelos de Arquitetura está em inglês;
Verificar plurais de botões de adição de módulos;
Na sequência em que se adicionam as visões, na tela de adição de Visão Comportamental, os nomes “stakeholders” não estão padronizados;
Títulos e itens das telas de adição de visões estão sem acento;
Verificar a possibilidade de realinhamento de textfields quando ficarem extensos (talvez uma mudança do TabularInline para StackedInline);
Quando se abre o link de pesquisa, ao escolher um dos times para se pesquisar, se clicar novamente em pesquisa, redireciona-se para a caixa de pesquisa do time siliqua e não para a seleção de times, como quando acessado do main.

Layout padronizado;
Botões padronizados (exceto que, em algumas telas, há botões tanto na parte superior quanto na parte inferior);
Alinhamento padronizado;

Experiência dos usuários

Usabilidade geral de nível ótimo. 
O sistema realiza o que é proposto, a inserção de dados ocorre de forma natural. Tratamento de erros disponível para algumas telas. 
Sistema de fácil usabilidade.
Há dificuldade em lembrar os nomes das funções (talvez por terem um viés muito técnico).
Número de passos para criação de modelo de arquitetura satisfatório.
Há um feedback da realização de rotinas.
Gostei muito da possibilidade de ordenação de resultados.
Gostei da distribuição e execução da pesquisa.
Gostei da geração de .pdf.
Não gostei da não padronização e acentuação na maioria das palavras (que talvez sejam nomes de variáveis).
Mudaria a exibição de itens na tela inicial e os nomes das funções/links para cadastro de informações.
 
