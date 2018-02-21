Aqui você encontrará os exercícios resolvidos do tópico de estruturas condicionais.

## Links rápidos
* Introdução
* Lembretes de programação
* Exercicios
  * Exercicio 1
  * Exercicio 2
  * Exercicio 3
  * Exercicio 4 
  * Exercicio 5

## Introdução

Estruturas condicionais são recursos da linguagem de programação que permitem o programador definir diferentes ações que podem ou não ser executadas se determinadas condições forem cumpridas. Na linguagem Python, as estruturas condicionais são definidas pelos comandos **if** *(se)*, **else** *(senão)* e **elif** *(senão se, uma junção do else + if)*, e as condições podem ser escritas utilizando tanto variáveis booleanas *(guardam **True** ou **False** como valor)*, quanto operadores relacionais, aritméticos e lógicos.

O comando **if** verifica se uma condição é verdadeira, e caso seja, o interpretador executará o bloco de código daquele **if**. Se a condição não for verdadeira, o interpretador não executará o bloco de código do **if** e partirá para a próxima linha (que pode ser um **elif**, um **else** ou até mesmo a continuação do código). Caso seja um **elif**, outra condição  será avaliada e o bloco de código daquele **elif** será executado caso a condição seja verdadeira. Se nenhuma condição for verdadeira, o bloco de código do **else** será executado.

Uma estrutura condicional é montada da seguinte forma:

```python
if (condicao1):
    # codigo que será executado se a condicao 1 for verdadeira (True)
elif (not condicao2):
    # codigo que será executado se a condicao 1 for falsa (False)
    # e se a condicao 2 for falsa (not False = True)
elif (condicao3 or condicao4):
    # codigo que será executado se a condicao1 for falsa (False)
    # se a condicao 2 for verdadeira (não True = False)
    # e se as condicoes 3 e/ou 4 forem verdadeiras (True/False ou True = True)
elif (condicao5 and condicao6):
    # codigo que será executado se a condicao 1 for falsa (False)
    # se a condicao 2 for verdadeira (not True = False)
    # se as condicoes 3 e 4 forem falsas (False or False = False)
    # e se ambas condicoes 3 e 4 forem verdadeiras (True and True = True)
else:
    # codigo que será executado se a condicao 1 for falsa (False)
    # se a condicao 2 for verdadeira (not True = False)
    # se as condicoes 3 e 4 forem falsas (False or False = False)
    # e se as condicoes 3 e/ou 4 forem falsas (True/False e False = False)
    # ou seja, todas as avaliações feitas anteriormente devem ser falsas
```

Um erro bastante comum é colocar um **if** ao invés de um **elif** em uma estrutura condicional que possui mais de uma condição. Quando essa troca acontece, comportamentos indesejados são observados na execução do programa. Exemplo:

```python
idade = 17
if (idade >= 0 and idade < 18):
    print("grupo 1")
if (idade >= 18 and idade < 65):
    print("grupo 2")
else:
    print("grupo 3")
```
Nesse exemplo, o programa exibirá tanto a string "grupo 1" quanto a string "grupo 3". Isso acontece pois o **else** só se relaciona com o segundo **if**, que verifica se a idade está entre 18 anos e 65 anos. Como a idade não está nesse intervalo, o programa não executa o segundo **if**, e então o **else** que está logo em seguida é executado.

## Lembretes de programação

