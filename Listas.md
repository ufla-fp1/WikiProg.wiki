Aqui você encontrará os exercícios resolvidos do tópico de listas.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Números Pares & Ímpares](#exercício-1---números-pares-e-ímpares)
  * [Exercício 2 - Temperatura Média Anual](#exercício-2---temperatura-média-anual)
  * [Exercício 3 - Calculando o dobro](#exercício-3---calculando-o-dobro)
  * [Exercício 4 - Exibindo números na ordem inversa](#exercício-4---exibindo-números-na-ordem-inversa)
  * [Exercício 5 - Selecionando palavras](#exercício-5---selecionando-palavras)
  * [Exercício 6 - Série de Fibonacci com listas](#exercício-6---série-de-fibonacci-com-listas)

## Introdução

Uma lista é um conjunto ordenado de valores (como um vetor em outras linguagens), onde cada valor é identificado por um índice. Os índices são iniciados em zero e atribuídos sequencialmente a partir deste. Os valores que compõem uma lista são chamados elementos.

As listas são similares a strings, que são conjuntos ordenados de caracteres, com a diferença de que os elementos de uma lista podem possuir qualquer tipo, ou seja, a lista pode conter quaisquer valores, incluindo valores de tipos mistos e até outras listas.

Uma lista pode ser criada de duas maneiras:
```python
# entrada com valores na mesma linha, tamanho nao importa
lista_reais = list( map( float, input().split() ) )
```
```python
# entrada com um valor por linha, tamanho importa
tamanho = 5
lista_r = [0] * tamanho
for i in range(tamanho):
    lista_r[i] = float(input())
```

Exemplo de manipulação dos elementos da lista:
```python
lista_i = list(map(int, input().split()))
print(lista_i[0])
lista_i[0] = 20
print(lista_i[0])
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
### Sintaxe para definição de subprogramas (procedimento ou função)

```python
def nome_subprograma(lista_parametros):
    #bloco de instruções
    #caso o subprograma seja do tipo função utilizar o comando return
```

### Criação de uma lista com valores do tipo float, entrada de um valor por linha

```python
tamanho = 5
lista_r = [0] * tamanho
for i in range(tamanho):
    lista_r = float(input())
```

### Criação de uma lista com valores do tipo float, entrada de vários valores na mesma linha
```python
lista_reais = list( map( float, input().split() ) )
```

### Exemplo de manipulação dos elementos de uma lista

```python
# criacao
lista_i = list(map(int, input().split()))
# acesso e manipulacao
print(lista_i[0])
lista_i[0] = 20
print(lista_i[0])
```

## Exercícios

### Exercício 1 - Números Pares e Ímpares

Faça um programa que leia 10 números inteiros positivos e armazene-os em uma lista. Armazene os números pares em uma lista chamada PAR e os números ímpares em uma lista denominada IMPAR. Exiba o conteúdo das três listas.
* Manipule a lista de valores com a estrutura de repetição while.
* Assuma que cada dado de entrada será fornecido em uma linha diferente.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/listas/exercicio01.py)

### Exercício 2 - Temperatura Média Anual
Faça um programa que receba a temperatura média de cada mês do ano e armazene-as em uma lista. Após isto, calcule a média anual das temperaturas e mostre todas as temperaturas acima da média anual, e em que mês elas ocorreram (exiba 1 para Janeiro, 2 para Fevereiro, e assim por diante).
* Manipule a lista de valores com a estrutura de repetição for.
* Assuma que todos os dados de entrada serão fornecidos em uma mesma linha.
* Função list(): converte um conjunto de dados para uma estrutura de dados do tipo lista

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/listas/exercicio02.py)

### Exercício 3 - Calculando o dobro
Faça um programa que receba 5 números reais do usuário e exiba o dobro de cada número.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/listas/exercicio03.py)
### Exercício 4 - Exibindo números na ordem inversa
Faça um programa que receba 8 números inteiros do usuário e os exiba em ordem inversa.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/listas/exercicio04.py)
### Exercício 5 - Selecionando palavras
Faça um programa que receba uma lista de strings e exiba na tela aquelas que possuam pelo menos 5 caracteres e que comecem com o prefixo in.

**Exemplo de Entrada:**
```
inacabado inutil bola inca inapto
```
**Exemplo de Saída:**
```
inacabado inutil inapto
```
[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/listas/exercicio05.py)
### Exercício 6 - Série de Fibonacci com listas
Faça um programa que peça ao usuário o tamanho da série de fibonacci (no mínimo 3), já que os dois primeiros já são definidos previamente. Dados da série pedida: F0 = 1, F1 = 2, Fn = Fn-1 + Fn-2. Usando um vetor, o programa calcula os demais membros da série e os armazena no vetor. Depois o programa mostra todos os números da série gerada numa mesma linha (sem pular linha!).

**Dica:** crie um vetor com o tamanho da série, na primeira posição do vetor (índice 0) armazene 1 (F0), na segunda posição armazene 2 (F1), e depois calcule os demais membros da série usando a fórmula de fibonacci ( Fn = Fn-1 + Fn-2 ).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/listas/exercicio06.py)