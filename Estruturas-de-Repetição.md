Aqui você encontrará os exercícios resolvidos do tópico de estruturas de repetição.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Caractere para sair](#exercício-1---caractere-para-sair)
  * [Exercício 2 - Números pares](#exercício-2---números-pares)
  * [Exercício 3 - Sequência de palavras](#exercício-3---sequência-de-palavras)
  * [Exercício 4 - Rendimento de uma poupança](#exercício-4---rendimento-de-uma-poupança)
  * [Exercício 5 - Tabuada](#exercício-5---tabuada)
  * [Exercício 6 - Soma de números naturais](#exercício-6---soma-de-números-naturais)
  * [Exercício 7 - Potência de números naturais](#exercício-7---potência-de-números-naturais)
  * [Exercício 8 - Números primos](#exercício-8---números-primos)
  * [Exercício 9 - Jogo da adivinhação](#exercício-9---jogo-da-adivinhação)
  * [Exercício 10 - Leitura de notas](#exercício-10---leitura-de-notas)
  * [Exercício 11 - Múltiplos de 3](#exercício-11---múltiplos-de-3)
  * [Exercício 12 - Múltiplos de 4 e menores que 100](#exercício-12---múltiplos-de-4-e-menores-que-100)
  * [Exercício 13 - Maior número de divisores](#exercício-13---maior-número-de-divisores)
  * [Exercício 14 - Obrigando usuário a digitar "CERTO"](#exercício-14---obrigando-usuário-a-digitar-certo)
  * [Exercício 15 - Menor](#exercício-15---menor)
  * [Exercício 16 - Impressão em ordem decrescente](#exercício-16---impressão-em-ordem-decrescente)
  * [Exercício 17 - Cálculo de média](#exercício-17---cálculo-de-média)
  * [Exercício 18 - Soma de números naturais 2](#exercício-18---soma-de-números-naturais-2)
  * [Exercício 19 - Fatorial](#exercício-19---fatorial)
  * [Exercício 20 - Cálculo de E](#exercício-20---cálculo-de-e)
  * [Exercício 21 - Soma de números naturais 3](#exercício-21---soma-de-números-naturais-3)
  * [Exercício 22 - Tabela de funções](#exercício-22---tabela-de-funções)
  * [Exercício 23 - Jogo da adivinhação 2](#exercício-23---jogo-da-adivinhação-2)
  * [Exercício 24 - Aplicação financeira](#exercício-24---aplicação-financeira)
  * [Exercício 25 - Caracteres em uma string](#exercício-25---caracteres-em-uma-string)
  * [Exercício 26 - Números primos 2](#exercício-26---números-primos-2)

## Introdução

As estruturas de repetição em python, são utilizadas para executar a mesma parte de um programa várias vezes, normalmente dependendo de uma condição. A linguagem Python possui duas estruturas de repetição:

* While
* For

A diferença entre quando usar utilizar o while e o for está em saber quantas vezes será necessário que se repita um bloco ou não. Sendo que para casos indeterminados se faz uso do while e casos determinados o for.

A sintaxe do comando de repetição while é a seguinte:

```python
while (expressao):
    # bloco de instrucoes
```

A sintaxe do comando de repetição for é a seguinte:

```python
for nome_variavel in range(definição_intervalo):
    # bloco de instruções
```

## Lembretes de programação
### Operadores Aritméticos
```python
+ """soma"""
-  """subtração"""
* """multiplicação"""
/ """divisão"""
// """parte inteira da divisao"""
% """resto da divisao"""
** """potencia"""
```

### Operadores Relacionais
```python
> """maior"""
< """menor"""
>= """maior igual"""
<= """menor igual"""
== """igual"""
!= """diferente"""
```

### Operadores Lógicos
```python
and """e"""
or """ou"""
not """não"""
```

### Entrada de dados simples (um valor por linha).
```python
nome_variavel = int(input()) """exemplo com leitura de um inteiro"""
```

### Entrada de dados com vários valores na mesma linha e várias variáveis.
```python
var_1, var_2 = map(int, input().split()) """exemplo com leitura de dois inteiros"""
```
### Saída de dados simples.
```python
nome = "Fulano"
idade = 20
print("Meu nome eh", nome, "e eu tenho", idade, "anos")
```
### Saída de dados em composição (dentro de uma string).
```python
nome = "Joao"
idade = 23
altura = 1.73
print("Meu nome é %s, tenho %d anos e %f metros de altura" %(nome,idade,altura))
```
### Saída de dados sem pular linha (mostrados na mesma linha).
```python
x = 30
y = 20
print("x + y =", end = " ")
print(x + y)
```

### Sintaxe de estruturas condicionais.
```python
if expressãoA:
       #bloco de instruções 1
elif expressãoB:
       #bloco de instruções 2
else:
       #bloco de instruções 3
```

### Importação de módulos.
```python
# importando todas as funções da biblioteca math
from math import * 
```
### Funções diversas.
```python
Código de um caractere: ord()
Arredondamento para cima: ceil()
Arredondamento para baixo: floor()
Arredondamento para mais próximo: round()
Módulo de um número: abs()
Raiz quadrada: sqrt()
```

### Operações básicas com strings.
```python
# atribuição e concatenação
s1 = "Python"
s2 = "é"
s3 = "legal"
print(s1+" "+s2+" "+s3)

# acesso individual a um caractere de uma string
s = "Ela é uma gata!"
print( s[5] ) 
```

### Sintaxe estruturas de repetição (while)
```python
while (expressao):
    # bloco de instrucoes
```

### Sintaxe estruturas de repetição (for)

```python
for nome_variavel in range(definição_intervalo):
    # bloco de instruções
```

## Exercícios

### Exercício 1 - Caractere para sair

Crie um programa que continue lendo caracteres do teclado até que a letra ‘s’ seja digitada.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio01.py)

### Exercício 2 - Números pares

Faça um programa que imprima no dispositivo de saída padrão todos os números pares de 0 até um número fornecido pelo usuário.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio02.py)

### Exercício 3 - Sequência de palavras

Faça um programa que leia uma sequência de palavras até que a palavra fim seja digitada. Informar a quantidade de palavras digitadas que possuíam mais do que cinco caracteres.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio03.py)

### Exercício 4 - Rendimento de uma poupança

Escreva um programa que pergunte o depósito inicial e a taxa de juros de uma poupança. Exiba os valores mês a mês para os 12 primeiros meses. Escreva o valor final encontrado na poupança ao final do período.


[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio04.py)

### Exercício 5 - Tabuada

Escreva um programa que exiba a tabuada de zero a dez de todos os números no intervalo [1,10].

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio05.py)

### Exercício 6 - Soma de números naturais

Faça um programa que some todos os números naturais no intervalo [1,N]. N será um número fornecido pelo usuário.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio06.py)

### Exercício 7 - Potência de números naturais

Faça um programa que peça dois números inteiros positivos, base e expoente, calcule e mostre o primeiro número elevado ao segundo número. Não utilize nenhuma função ou operador que realize diretamente a potência.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio07.py)

### Exercício 8 - Números primos

Faça um programa que peça um número inteiro positivo e determine se ele é ou não um número primo. Um número primo é aquele que é divisível somente por ele mesmo e por 1.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio08.py)

### Exercício 9 - Jogo da adivinhação

Faça um jogo de adivinhação de números. Nesse jogo, o programador deve definir um número a ser adivinhado pelos jogadores. Caso o jogador não acerte, o programa deve dizer se o número a ser acertado é maior ou menor do que o que ele chutou e deixar ele tentar novamente.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio09.py)

### Exercício 10 - Leitura de notas

Elaborar um programa que faça a leitura de várias notas, até que se digite um número negativo. O programa tem que retornar a maior e a menor nota lida.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio10.py)

### Exercício 11 - Múltiplos de 3

Faça um programa que receba do usuário dois números inteiros a e b (sendo b > a) e exiba na tela todos os números múltiplos de 3, tal que, a < m1,m2,... < b.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio11.py)

### Exercício 12 - Múltiplos de 4 e menores que 100

Faça um programa que exiba na tela todos os números inteiros, positivos, múltiplos de 4 e menores que 100

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio12.py)

### Exercício 13 - Maior número de divisores

Faça um programa para descobrir, dentre um conjunto de números inteiros positivos, aquele que tem o maior número de divisores. O programa deve primeiro receber o tamanho do conjunto de números e, em seguida, deverá receber os números a serem verificados. O programa deverá então calcular a quantidade de divisores de cada um e exibir aquele que tenha o maior número de divisores, bem como a sua quantidade de divisores.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio13.py)

### Exercício 14 - Obrigando usuário a digitar "CERTO"

Faça um programa que obrigue o usuário a digitar um número real diferente de ZERO.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio14.py)

### Exercício 15 - Menor

Queremos encontrar o menor de uma quantidade indeterminada de valores reais. A quantidade de valores só é determinada em tempo de execução.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio15.py)

### Exercício 16 - Impressão em ordem decrescente

Faça um programa que exiba de trás para frente todos os números ímpares menores que 20. Utilize o comando for.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio16.py)

### Exercício 17 - Cálculo de média

Faça um programa que receba N números do usuário, calcule e mostre a média deles. Obs: você deve usar o comando for.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio17.py)

### Exercício 18 - Soma de números naturais 2

Escreva um programa que leia dois valores e que calcule e escreva a soma dos inteiros existentes entre os dois valores lidos (incluindo os valores lidos). Considere que o segundo valor sempre será maior do que o primeiro.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio18.py)

### Exercício 19 - Fatorial

Faça um programa que recebe o valor de um número inteiro e calcule o fatorial desse número.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio19.py)

### Exercício 20 - Cálculo de E

Escreva um programa que leia um número inteiro positivo N e que calcule o valor de E.
```
E = 1 + (1/1!) + (1/2!) + (1/3!) + ... + (1/n!)
```
[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio20.py)

### Exercício 21 - Soma de números naturais 3

Escreva um programa para somar todos os números digitados pelo usuário, até que seja digitado o número 0.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio21.py)

### Exercício 22 - Tabela de funções

Escreva um programa que recebe um número n e, para cada um dos valores i de 1 a n, mostra i² , log(i) e sin(i).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio22.py)

### Exercício 23 - Jogo da adivinhação 2

Escreva um programa em que o usuário deve adivinhar um número entre 1 e 1000 "pensado" pelo computador. O usuário terá infinitas chances para acertar. Caso o usuário erre o número, o programa deverá dar uma dica exibindo se o usuário deverá tentar um número maior ou menor. Utilize a função randint da biblioteca random para definir o número.

Exemplo:
```python
from random import randint

# um número aleatório entre 1 e 10
x = randint(1, 10) 
```

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio23.py)

### Exercício 24 - Aplicação financeira

Suponha que em uma determinada aplicação financeira, ao fim de cada mês você recebe p% sobre o valor atualmente aplicado. Faça um programa, utilizando repetição, que recebe o valor inicial a ser aplicado, p e o número de meses que este valor ficará aplicado e determina quanto o cliente terá ao fim do último mês.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio24.py)

### Exercício 25 - Caracteres em uma string

Faça um programa que recebe uma string e um caractere, e determina quantas vezes este caractere aparece na string.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio25.py)

### Exercício 26 - Números primos 2

Faça um programa para exibir todos os números primos em um intervalo [a-b].

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-de-repeticao/exercicio26.py)

