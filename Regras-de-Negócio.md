### **Versão 0.1.0**

### Histórico da Revisão

| Data       | Versão | Descrição            | Autor         |
|------------|--------|----------------------|---------------|
| 07/09/2016 | 0.1.0  | Criação do documento | Eduardo Vital |

RN01: Exibição de Listas
========================

Contexto
--------

Sempre que o sistema for exibir uma lista de objetos.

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

RN02: Tamanho de Telas
======================

Contexto
--------

Definição sobre os diferentes tamanhos de telas exibidos em que o sistema pode ser exibido.

Especificações
--------------

Os tamanhos de tela são definidos apenas em relação a largura da tela em pixel(px) utilizando a lista abaixo:

1.	Tela muito pequena: < 768px.
2.	Tela pequena: >= 768px.
3.	Tela média: >= 992px.
4.	Tela larga: >= 1200px.
