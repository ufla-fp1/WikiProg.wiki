Aqui você encontrará os exercícios resolvidos do tópico de dicionários.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Classificação de um carro](#exercício-1---classificação-de-um-carro)
  * [Exercício 2 - Vogais](#exercício-2---vogais)
  * [Exercício 3 - Distância entre dois pontos](#exercício-3---distância-entre-dois-pontos)
  * [Exercício 4 - Dados dos atletas](#exercício-4---dados-dos-atletas)
  * [Exercício 5 - Doadores de sangue](#exercício-5---doadores-de-sangue)
  * [Exercício 6 - Stormtroopers](#exercício-6---stormtroopers)


## Introdução

Outra estrutura de dados muito útil embutida em Python é o dicionário. É uma estrutura parecida com a lista, mas possui propriedades de acesso diferentes. Dicionários são delimitados por chaves: {}, e contém uma lista de pares chave:valor separada por vírgulas.

Diferente das listas, string, e outras sequências indexadas por inteiros, dicionários são indexados por chaves (keys), que podem ser de qualquer tipo imutável (como strings). Uma forma de visualizar como dicionários funcionam é vê-los como um conjunto não ordenado de pares chave-valor. Essas chaves são únicas em uma dada instância do dicionário, caso um valor que já foi atribuido a uma chave seja usado novamente, o valor associado é alterado para um novo valor, caso não existe, o par chave:valor será adicionado no dicionário.

```python
# criando um dicionário simples

dicionario = {"chave1": 1, "chave2": 2}

# adicionando novos valores no dicionário

 dicionario["chave3"] = 3

# criando uma lista de dicionários
tamanho = 5
lista_dic = []
for i in range(tamanho):
    dic = {}
    dic["nome"] = input()
    dic["idade"] = int(input())
    lista_dic.append(dic)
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
### Criação de um dicionário simples
```python
dicionario = {"chave1": 1, "chave2": 2}
```

### Adicionando novos valores em um dicionário já existente
```python
dicionario = {"chave1": 1, "chave2": 2}
dicionario["chave3"] = 3
```

### Criando uma lista de dicionários
```python
tamanho = 5
lista_dic = []
for i in range(tamanho):
    dic = {}
    dic["nome"] = input()
    dic["idade"] = int(input())
    lista_dic.append(dic)

```

## Exercícios

### Exercício 1 - Classificação de um carro

Elabore um programa que utilize um vetor associativo (dicionário) para armazenar as informações de um dado carro. As informações a serem armazenadas são: fabricante, modelo, ano, cor e preço. Seu programa deverá então ler a informação do ano atual e informar se o carro é novo (ano fabricação => ano atual), seminovo (ano fabricação => últimos 4 anos), ou velho (ano fabricação => mais do que 4 anos).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/dicionarios/exercicio01.py)
### Exercício 2 - Vogais

Escreva um programa que gere um dicionário, onde cada chave seja uma vogal, e seu valor seja o número de vezes que aquela vogal é encontrada em uma frase lida.

**Exemplo de entrada:**
```
O rato
```
**Exemplo de saída:**
```
{“a”: 1, “e”:0, ”i”: 0, “o”: 2, “u”: 0}
```

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/dicionarios/exercicio02.py)
### Exercício 3 - Distância entre dois pontos

Faça um programa que leia do teclado pares de coordenadas (x,y) de dois pontos no plano cartesiano, seu programa deve exibir a distância entre estes dois pontos. Utilize um dicionário para representar as coordenadas de um ponto no plano (posições X e Y).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/dicionarios/exercicio03.py)
### Exercício 4 - Dados dos atletas

Crie uma dicionário representando um atleta. Esse dicionário deve conter o nome do atleta, seu esporte, idade e altura. Agora, escreva um programa que leia os dados de cinco atletas, armazenando as informações em uma lista. Calcule e exiba os nomes dos atletas mais alto e mais velho.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/dicionarios/exercicio04.py)
### Exercício 5 - Doadores de sangue

Faça um programa que leia n doadores de sangue (nome e tipo sanguíneo), e guarde essas informações em uma lista de dicionários. Após isso, seu programa deverá ler um tipo sanguíneo. O algoritmo deve mostrar quais pessoas podem doar sangue para este tipo sanguíneo.

| Tipo sanguíneo | Recebe de   |
| -------------- | ----------- |
| A              | A, O        |
| B              | B, O        |
| AB             | AB, A, B, O |
| O              | O           |

Seu programa deve exibir as pessoas na ordem do mais compatível para o menos compatível (de acordo com a tabela).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/dicionarios/exercicio05.py)
### Exercício 6 - Stormtroopers

Em uma galáxia muito distante, a Primeira Ordem decidiu pressionar seus recrutadores Stormtroopers para aumentar seu exército. Para fazer isso, eles resolveram fazer um levantamento a fim de descobrir de quais planetas vinham as maiores contribuições para suas tropas.

Você foi recrutado pelos generais para o levantamento e para isso deve fazer um programa que leia um vetor de registros com os dados dos Stormtroopers. Cada registro deve ter os campos: nome, planeta de origem e número de batalhas que o Stormtrooper participou. O programa deverá então calcular, para cada planeta, o número de Stormtroopers que vieram de lá (guardando essas informações de cada planeta em um registro). Por fim, o programa deverá exibir o vetor de registros com os dados dos planetas.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/dicionarios/exercicio06.py)