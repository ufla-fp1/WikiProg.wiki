Aqui você encontrará os exercícios resolvidos do tópico de dicionários.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * Exercício 1
  * Exercício 2
  * Exercício 3
  * Exercício 4

## Introdução

Outra estrutura de dados muito útil embutida em Python é o dicionário. É uma estrutura parecida com a lista, mas possui propriedades de acesso diferentes. Dicionários são delimitados por chaves: {}, e contém uma lista de pares chave:valor separada por vírgulas.

Diferente das listas, string, e outras sequências indexadas por inteiros, dicionários são indexados por chaves (keys), que podem ser de qualquer tipo imutável (como strings). Uma forma de visualizar como dicionários funcionam é vê-los como um conjunto não ordenado de pares chave-valor. Essas chaves são únicas em uma dada instância do dicionário, caso um valor que já foi atribuido a uma chave seja usado novamente, o valor associado é alterado para um novo valor, caso não existe, o par chave:valor será adicionado no dicionário.

```python
"""Criando um dicionario simples"""

dicionario = {"chave1" : valor1, "chave2" : valor2, ... ,"chaveN" : valorN} 

"""Criando uma lista de dicionarios"""

lista = [0] * n

for i in range(n):
  lista[i] = {"chave1": "","chave2": "", "chaveN": "" }

for cont in range(n):
  lista[cont]["chave1"] = tipo_dado(input())
  lista[cont]["chave2"] = tipo_dado(input())
  lista[cont]["chave3"] = tipo_dado(input())
  lista[cont]["chaveN"] = tipo_dado(input())
```

## Lembretes de programação

## Exercícios