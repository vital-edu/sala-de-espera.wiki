### **Versão 0.3.2**

### Histórico da Revisão

| Data       | Versão | Descrição                                      | Autor         |
|------------|--------|------------------------------------------------|---------------|
| 01/09/2016 | 0.1.0  | Adicionado Diagrama de Caso de Uso             | Eduardo Vital |
| 01/09/2016 | 0.1.1  | Correção no Diagrama de Caso de Uso            | Eduardo Vital |
| 02/09/2016 | 0.2.0  | Atualizado o Diagrama de Caso de Uso           | Eduardo Vital |
| 04/09/2016 | 0.2.1  | Atualizado o Diagrama de Caso de Uso           | Eduardo Vital |
| 04/09/2016 | 0.3.0  | Adicionado descrução dos atores do sistema     | Eduardo Vital |
| 04/09/2016 | 0.3.1  | Adicionado Resumo de Casos de Uso prioritários | Eduardo Vital |
| 04/09/2016 | 0.3.2  | Corrigindo Diagrama de Caso de Uso             | Eduardo Vital |

Introdução
==========

Esse documento descreve os requisitos funcionais do sistema atráves da especificação de casos de uso.

Para uma visão geral do dos requisitos funcionais macros do sistema, utilizou-se o Diagrama de Caso de Uso.

Diagrama de Caso de Uso
=======================

### Versão 2.1

![Diagrama de Caso de Uso - v2.2](https://github.com/vital-edu/sala-de-espera/wiki/images/user_case_diagram_v2.2.png)

### Versões antigas

-	[Diagrama de Caso de Uso: versão 1.0](https://github.com/vital-edu/sala-de-espera/wiki/images/user_case_diagram_v1.0.png)
-	[Diagrama de Caso de Uso: versão 1.1](https://github.com/vital-edu/sala-de-espera/wiki/images/user_case_diagram_v1.1.png)
-	[Diagrama de Caso de Uso: versão 2.0](https://github.com/vital-edu/sala-de-espera/wiki/images/user_case_diagram_v2.0.png)
-	[Diagrama de Caso de Uso: versão 2.1](https://github.com/vital-edu/sala-de-espera/wiki/images/user_case_diagram_v2.1.png)

Atores
======

Bem vindo a wiki do Sala de Espera

-	Visitante: ator que acessa o sistema sem estar logado.
-	Usuário: ator que está logado no sistema
	-	Funcionário: Usuário que vende serviço no sistema.
	-	Administrador: Funcionário que administra o sistema Sala de Espera
	-	Cliente: Usuário que compra serviço no sistema.

Casos de Uso - Versão Resumida
==============================

Visualizar Serviço
------------------

Qualquer ator do sistema, ao acessar o Sala de Espera tem a opção de visualizar todos os serviços ofertados pelo estabelecimento. Os serviços devem ser apresentados em forma de lista ou graade, e devem conter um nome, uma descrição e o valor do serviço. O ator tem a opção de selecionar um serviço para poder visualizar seus detalhes, como profissionais que vendem o serviço, e horários disponíveis. Haverá um opção ao lado de cada serviço para comprá-lo.

### Visualizar Serviço como Visitante

Caso seja um Visitante, a opção de comprar o serviço, ao ser clicada, levará à página de login, sendo informado à ele que é necessário realizar o login ou cadastro antes de poder contratar um serviço. Após logar no sistema, o usuário deverá ser redirecionado para a página de compra do serviço.

### Visualizar Serviço como Cliente

Caso seja um Cliente, o mesmo deverá ser redirecionado diretamente para a página de compra do serviço.

Visualizar Perfil de Funcionário
--------------------------------

Qualquer ator do sistema poderá visualizar o Perfil do Funcionário. Na página de perfil do funcionário deverá aparecer todas as informações públicas do funcionário. Caso quem esteja visualizando o perfil seja o dono do perfil, deverá aparecer a opção de editar as informações e também deverá ser exibido qualquer informação privada com um indicador de que aquela informação é privada.

Visualizar Agenda
-----------------

Esse caso de uso será incluído em outros casos de uso mais específicos e deverá ser responsável por mostrar em uma calendário semanal ou mensal, todos os horários disponíveis para agendamento. Haverá ocasiões em que deverá ser mostrado apenas os horários de um serviço em particular e outros casos em que deverá ser mostrado a disponibilidade de todos os serviços. Também deverá ser capaz de filtar horário por funcionário, dependendo de qual caso de uso incluí esse caso de uso.

### Visualizar Agenda do Salão

Esse caso de uso será responsável por mostrar o calendário geral de todo o salão, contendo filtros para mostrar apenas determinados serviços e/ou funcionários. Deverá ter a opção de visualização semanal e diária. Ao clicar em um horário, deverá mostrar os serviços daquele horário, e ao ser clicado em um serviçõ, deverá mostrar as informações sobre aquele serviçõ, incluindo a opção de contratá-lo

Cadastrar Cliente
-----------------

Esse caso de uso deverá estar disponível apenas para Visitante e deverá estar acessível por todo o sistema. Ao ser acionado deverá ser exibido um formulário de cadastro com as informações a serem preenchidas pelo novo cliente.

Gerenciar Sessão
----------------

Esse caso de uso deverá estar disponível apenas para Visitante e deverá estar acessível por todo o sistema. Ao ser acionado deverá exibir um formulário para que o usuário insira as informações de login.

Avaliar Serviço
---------------

Contratar Serviço
-----------------

Realizar Pagamento
------------------

Agendar Serviço
---------------

Visualizar Ranking
------------------

### Visualizar Ranking dos Clientes

### Visualizar Ranking dos Funcionários

Gerenciar Perfil
----------------

Gerenciar Oferta de Serviços
----------------------------

Gerenciar Promoções
-------------------

Gerenciar Funcionários
----------------------

Gerenciar Finanças
------------------
