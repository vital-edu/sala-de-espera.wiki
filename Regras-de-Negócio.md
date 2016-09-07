### **Versão 0.2.0**

### Histórico da Revisão

| Data       | Versão | Descrição            | Autor         |
|------------|--------|----------------------|---------------|
| 07/09/2016 | 0.1.0  | Criação do documento | Eduardo Vital |
| 07/09/2016 | 0.2.0  | Adicionando RNs      | Eduardo Vital |

RN01: Exibição de Listas
========================

Informações
-----------

-	Mutabilidade: Alta
-	Importância: Média

Contexto
--------

Exibição de listas de objetos.

### Exemplos

-	Lista de serviços
-	Lista de usuários
-	Lista de comentários

Especificações
--------------

1.	Deve haver as seguintes opções de ordenação:
	-	Alfabética (Padrão): de a-Z e de Z-a.
	-	Criação: de obejeto mais recente para objeto mais antigo e também na ordem inversa.
2.	Sempre que houver empate em qualquer um dos critérios acima, o critério de desempate será um das outras formas de ordenação.
3.	Quando houver muitos objetos a serem exibidos deve-se implementar um sistema de paginação obdecendo as seguintes orientações:
	-	Máximo de 20 itens por página em telas grandes e médias. \[[RN02](Regras-de-Negócio#rn02-tamanho-de-telas)\]
	-	Máximo de 10 itens por página em telas pequenas e muito pequenas. \[[RN02](Regras-de-Negócio#rn02-tamanho-de-telas)\]
4.	Deve-se exibir ao menos o título do objeto.
5.	Se a quantidade de objetos a ser mostrado for muita grande a ponto de gerar instabilidade do sistema, deve-se realizar o carregamento gradativo da lista.

RN02: Tamanho de Telas
======================

Informações
-----------

-	Mutabilidade: Alta
-	Importância: Baixa

Contexto
--------

Telas em que o sistema pode ser exibido.

Especificações
--------------

Os tamanhos de tela são definidos apenas em relação a largura da tela em pixel(px) utilizando a lista abaixo:

1.	Tela muito pequena: < 768px.
2.	Tela pequena: >= 768px.
3.	Tela média: >= 992px.
4.	Tela larga: >= 1200px.

*Referência:* \[[w3schools - Bootstrap](http://www.w3schools.com/bootstrap/bootstrap_grid_system.asp)\]

RN03: Abortar Operação
======================

Informações
-----------

-	Mutabilidade: Baixa
-	Importância: Média

Contexto
--------

Na execução de qualquer caso de uso.

Especificações
--------------

1.	Para garantir que o usuário tenha controle sobre suas ações, na execução de qualquer caso de uso, haverá sempre o botão **Voltar** nas telas de informativas do sistema, que ao ser pressionado retornará à tela anterior.
2.	Em telas de formulários, o botão Voltar será substituído pelo botão **Cancelar** para se adequar melhor ao contexto.
3.	Quando uma tela informativa for acessada diretamente, o botão **Voltar** não deve ser exibido.
4.	Quando uma tela de formulário for acessada diretamente, o botão **Cancelar** ao ser pressionado deve retornar à página inicial.
5.	Sempre que não for possível armazenar a tela anterior em que o usuário estava, ambos os botões **Voltar** e **Cancelar** devem levar à tela inicial do sistema.
6.	Quando o usuário estiver em uma tela de formulário, e houver telas de formulário que antecedem a tela atual, deve ser exibido ambos os botões **Voltar** e **Cancelar**

RN04: Agenda de Serviços
========================

Informações
-----------

-	Mutabilidade: Média
-	Importância: Alta

Contexto
--------

Na execução de casos de uso em que é necessário exibir os horários de serviços ofertados.

Especificações
--------------

1.	Deve ser possível mostrar a agenda das seguintes formas:
	-	Diário (Padrão): mostra todos os horários a partir de 08h até às 21h
	-	Semanal: mostra os dias de forma semanal
	-	Mensal: mostra os dias de forma mensal
2.	Quando houver horário ou dia em que há possibilidade de comprar serviço, o mesmo deve estar destacado para o usuário do sistema.
3.	Quando houver horário ou dia em que não há possibilidade de comprar serviço, o mesmo deve estar destacado para o usuário do sistema.
4.	Não se deve mostrar informações que identifiquem o cliente que comprou o serviço para outro usuário que não seja ele mesmo ou o Funcionário que ofertou o serviço.

RN05: Detalhes dos Serviços
===========================

Informações
-----------

-	Mutabilidade: Média
-	Importância: Média

Contexto
--------

Sempre que for exibido detalhes sobre um serviço.

Especificações
--------------

1.	Detalhes do serviço que devem ser exibidos:

| Campo                 | Descrição                                 |
|-----------------------|-------------------------------------------|
| Nome                  | Nome do serviço ofertado                  |
| Funcionário Ofertante | Nomde do funcionário que oferta o serviço |
| Preço                 | Preço do serviço em reais                 |

RN06: Formulário de Cliente
===========================

Informações
-----------

-	Mutabilidade: Alta
-	Importância: Alta

Contexto
--------

Em formulário de edição/criação de Cliente.

Especificações
--------------

Campos que devem ser exibidos e sua obrigatoriedade de preenchimento:

| Campo                | Obrigatório |
|----------------------|-------------|
| Nome                 | Sim         |
| Apelido              | Não         |
| CPF                  | Sim         |
| RG                   | Sim         |
| Telefones            | Sim         |
| Email                | Sim         |
| Senha                | Sim         |
| Confirmação de senha | Sim         |

### Informações sobre formato e máscara:

1.	Nome: campo de texto curto
2.	Apelido: campo de texto curto
3.	CPF
	-	deve permitir apenas digitos
	-	os dois últimos digitos da direita devem ser precedidos por traço(-)
	-	da esquerda para a direta, após o traço(-), deve-se colocar um ponto(.) a cada 3 digitos
4.	RG: da esquerda para a direta deve-se colocar um ponto(.) a cada 3 digitos
5.	Telefone
	-	deve permitir apenas digitos
	-	os dois primeiros digitos devem ser cercados por parênteses: (xx)
	-	da direita para a esquerda deve-se colocar um traço(-) após o 4º digito
	-	deve haver espaço apenas para 11 digitos no campo 4.
6.	Email: campo de texto

### Informações sobre validadores:

1.	Nome
	-	deve ter tamanho entre 0 e 100 caracteres
	-	deve ser composto apenas por letras [A-z], sendo permitido o uso de espaço entre as letras (exceto no ínicio ou no fim).
2.	Apelido
	-	deve ter tamanho entre 0 e 20 caractere
	-	deve ser composto apenas por letras [A-z].
3.	CPF: Deve-se utilizar o algorítmo ofical de validação de CPF
4.	RG: Deve-se utilizar o algorítmo ofical de validação de RG
5.	Telefone: verificar em cada elemento da lista de telefones
	-	DDD: verificar se há dois digitos de DDD e se eles existem na tabela oficial de DDDs do Brasil
	-	Demais digitos: verificar se possuem tamanho igual a 8 ou 9 e que é composto somente de digitos.
6.	Email
	-	verificar se possui possui apenas 1 arroba(@) e que o mesmo é precedido e sucedido por uma letra[A-z].
	-	verificar que após o arroba exista ao menos um ponto(.) precido e sucedido por uma letra[A-z].
	-	verificar que não há nenhuma caractere especial[-,\_, ., +] dupĺo(um atrás do outro).

### Mensagens de falha de validação

Não será especificado o conteúdo das mensagens de falha na validação, porém as mensagens devem obedecer os seguintes critérios:

-	informar de forma clara e objetiva quais foram os campos que não passaram na validação
-	informar de forma clara e objetiva porque a validação falhou em cada campo
-	as mensagens devem se destacar do restante da tela, evitando que o usuário não as perceba
