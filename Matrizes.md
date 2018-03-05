Aqui você encontrará os exercícios resolvidos do tópico de matrizes.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Matriz de inteiros](#exercício-1----matriz-de-inteiros)
  * [Exercício 2 - Soma de Colunas](#exercício-2----soma-de-colunas)
  * [Exercício 3 - Trocas dentro de uma Matriz](#exercício-3----trocas-dentro-de-uma-matriz)
  * [Exercício 4 - Somando Matrizes](#exercício-4----somando-matrizes)

## Introdução

Enquanto que uma lista homogênea unidimensional pode ser considerada um vetor (cresce em apenas uma direção), uma matriz pode ser considerada uma lista de dados homogênea bidimensional (ela pode crescer em mais de uma direção). Sendo que as mesmas operações que são realizadas para um vetor são validas para uma matriz, a única diferença está na quantidade de índices necessária para se acessar cada um de seus elementos.

Existem duas formas de se criar uma matriz
```python
# criação de uma matriz já preenchida
linhas = 5
matriz = []
for i in range(linhas):
    linha = list(map(int, input().split())
    matriz.append(linha)
```

```python
# criação de matriz em que todos elementos são 0
linhas = 5
colunas = 5
matriz = []
for i in range(linhas):
       matriz.append([])
       for j in range(colunas):       
           matriz[i].append(0)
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
### Criação de uma matriz já preenchida
```python
linhas = 5
matriz = []
for i in range(linhas):
    linha = list(map(int, input().split())
    matriz.append(linha)
```
### Criação de uma matriz nula, para ser preenchida depois
```python

linhas = 5
colunas = 5
matriz = []
for i in range(linhas):
       matriz.append([])
       for j in range(colunas):       
           matriz[i].append(0)
```
## Exercícios

### Exercício 1 - Matriz de inteiros
Escreva um programa que leia uma matriz 2x2 de números inteiros e calcule o determinante desta matriz. Assuma que cada dado de entrada será fornecido em uma linha diferente.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/matrizes/exercicio01.py)

### Exercício 2 - Soma de Colunas
Elabore um programa que leia uma matriz 4x5 de inteiros e calcule a soma dos elementos de cada coluna, armazenando o resultado da soma, em uma lista de 5 elementos. Assuma que cada dado de entrada será fornecido em uma linha diferente.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/matrizes/exercicio02.py)

### Exercício 3 - Trocas dentro de uma Matriz
Crie um programa que leia uma matriz 5x5 e troque os elementos da linha 3 pela coluna 3 e vice-versa.

**Exemplo de entrada:**
<pre>
4 3 <b>2</b> 6 7
5 3 <b>2</b> 3 6
<b>7</b> <b>4</b> <b>2</b> <b>7</b> <b>4</b>
8 4 <b>1</b> 3 5
3 8 <b>4</b> 6 2
</pre>
**Exemplo de saída:**
<pre>
4 3 <b>7</b> 6 7
5 3 <b>4</b> 3 6
<b>2</b> <b>2</b> <b>2</b> <b>1</b> <b>4</b>
8 4 <b>7</b> 3 5
3 8 <b>4</b> 6 2
</pre>
[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/matrizes/exercicio03.py)

### Exercício 4 - Somando Matrizes

Faça um programa que soma duas matrizes de números inteiros de tamanho 3x3

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/matrizes/exercicio04.py)