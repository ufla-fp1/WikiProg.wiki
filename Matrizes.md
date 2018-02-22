Aqui você encontrará os exercícios resolvidos do tópico de matrizes.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * Exercício 1
  * Exercício 2
  * Exercício 3
  * Exercício 4

## Introdução

Enquanto que uma lista homogênea unidimensional pode ser considerada um vetor (cresce em apenas uma direção), uma matriz pode ser considerada uma lista de dados homogênea bidimensional (ela pode crescer em mais de uma direção). Sendo que as mesmas operações que são realizadas para um vetor são validas para uma matriz, a única diferença está na quantidade de índices necessária para se acessar cada um de seus elementos.

Declarando uma matriz:
```python
matriz = [0]*n
   for i in range(len(matriz)):
       matriz[i] = [0] * m

for i in range(len(matriz)):
   for j in range(len(matriz[0])):
       matriz[i][j] = tipo_dado(input())
```

## Lembretes de programação

## Exercícios