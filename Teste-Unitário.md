***

***
# SISTEMA: SILIQUA
#### MÓDULO: ADMINISTRADOR.
#### OBJETIVO: Testar as funcionalidades ligadas ao administrador do sistema.
##### CASO DE TESTE N – 01 – Cadastrar Tipo de Decisão.
###### CASO DE TESTE DESCRIÇÃO: Cadastrar um Tipo de Decisão no sistema.
###### CONDIÇÃO INICIAL: Ter um usuário cadastrado. Pertencer ao grupo administrador.

**** 
##### Fluxo Básico
* **1:** Cadastre um Tipo de Decisão preenchendo o campo nome. / **RESULTADO ESPERADO:**Tipo de Decisão Cadastrado

***

##### FLUXO ALTERNATIVO
* **1:** Repita o passo 1 com usuário normal./ **RESULTADO ESPERADO:** Não é possível executar nenhuma das opções se ousuário não for administrador.
* **2:** Repita o passo 1 sem preencher o campo nome./ **RESULTADO ESPERADO:** Mensagem de erro informando
que o campo é obrigatório.


***
### Resultado do Teste
* Passed

### Nome do Testador
* Siliqua


### SPRINT/RELEASE
* 0601

### Data do Teste
* 20/04/2015