Aqui você encontrará os exercícios resolvidos do tópico de modularização.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Maior valor](#exercício-1---maior-valor)
  * [Exercício 2 - Calculando E](#exercício-2---calculando-e)
  * [Exercício 3 - Maior elemento](#exercício-3---maior-elemento)
  * [Exercício 4 - Equação de segundo grau](#exercício-4---equação-de-segundo-grau)
  * [Exercício 5 - Calculando o dobro](#exercício-5---calculando-o-dobro)
  * [Exercício 6 - Área do círculo](#exercício-6---área-do-círculo)
  * [Exercício 7 - Quantidade de vogais em uma string](#exercício-7---quantidade-de-vogais-em-uma-string)
  * [Exercício 8 - Equação do 2º Grau](#exercício-8---equação-do-2º-grau)
  * [Exercício 9 - Validando valores inteiros](#exercício-9---validando-valores-inteiros)
  * [Exercício 10 - Fatorial ou Fibonacci](#exercício-10---fatorial-ou-fibonacci)
  * [Exercício 11 - Números Harshad](#exercício-11---números-harshad)
  * [Exercício 12 - Condensação de strings](#exercício-12---condensação-de-strings)
  * [Exercício 13 - Tiro ao alvo](#exercício-13---tiro-ao-alvo)


## Introdução

A linguagem Python nos oferece uma sub-rotina para criarmos programas modulares e estruturados que são as funções(def). Função é um bloco de programa (trecho de código) contendo início e fim, identificado por um nome, através do qual será referenciado em qualquer parte do programa principal ou da sub-rotina chamadora.

Funções são pequenos trechos de código reutilizáveis. Elas permitem da rum nome a um bloco de comandos e rodar esse bloco usando o nome a partir de qualquer lugar do programa, quantas vezes você quiser.

```python
def nome_subprograma(lista_parametros):
    #bloco de instruções
    #caso o subprograma seja do tipo função utilizar o comando return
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

## Exercícios

### Exercício 1 - Maior Valor

Escrever um programa que leia 10 valores do dispositivo de entrada padrão e indique qual o maior valor fornecido.
* Será fornecido um valor por linha.
* Para isto, desenvolva uma função para determinar o maior valor entre dois números.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio01.py)

### Exercício 2 - Calculando E

Dada a expressão E abaixo:

```
E = 1 + (1/1!) + (1/2!) + (1/3!) +...
```

Faça um programa que leia um inteiro positivo N, que indica a quantidade de termos a serem considerados na expressão E, e retorne o valor da mesma.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio02.py)

### Exercício 3 - Maior elemento

Desenvolva um programa que determine o maior elemento de uma lista qualquer. Para isso, implemente:
* Uma função maior2 que retorne o maior de dois elementos.
* Uma função maiorLista que retorne o maior elemento de uma lista. Esta função deve utilizar a função maior2.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio03.py)

### Exercício 4 - Equação de segundo grau

Crie um subprograma que receba os coeficientes de uma equação de 2o grau e retorne as raízes desta equação. Utilize uma lista para armazenar os coeficientes e outra para armazenar as raízes. Se não houver raízes reais assuma como saída valores iguais a zero.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio04.py)

### Exercício 5 - Calculando o dobro

Faça um procedimento que receba um número e imprima o dobro dele. Faça também um programa para testar seu procedimento, calculando o dobro dos números: 2, 95 e -4.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio05.py)

### Exercício 6 - Área do círculo

Crie uma função que calcula a área de um círculo a partir do seu raio. Faça um programa que obtenha vários raios do usuário e exiba a área de cada círculo. O programa terminará quando o usuário digitar o valor zero.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio06.py)

### Exercício 7 - Quantidade de vogais em uma string

Crie um programa que receba uma string e exiba a quantidade de vogais da string. Construa o programa para que ele funcione de acordo com as instruções abaixo:

a) Faça uma função que verifica se uma letra passada por parâmetro existe na palavra “aeiou” (retornando um valor lógico).

b) Faça uma segunda função que receba uma palavra por parâmetro e, para cada letra dessa palavra, chame a função anterior para verificar se ela é uma vogal ou não. Caso seja, contabilize a letra como vogal.

c) Faça o subprograma principal que receba a string e chame a função anterior, exibindo o resultado.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio07.py)

### Exercício 8 - Equação de segundo grau

Crie um programa que calcula as raízes de uma equação do 2º Grau, com as seguintes características:

* Deve ter uma função que calcula o delta.
* Deve ter outra função que calcula as raízes utilizando a função anterior. Essa função deve retornar três valores:    
(1) um valor lógico indicando se foram encontradas as raízes ou não    
(2) o valor da primeira raiz e    
(3) o valor da segunda raiz.    

Obs: caso as raízes não existam a primeira e a segunda raiz devem ser retornadas como zero.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio08.py)

### Exercício 9 - Validando valores inteiros

Tião criou um programa para a padaria do seu pai. Nesse programa o funcionário da padaria precisa informar o código do produto e a quantidade na hora que os clientes vão pagar a conta.

Mas Tião percebeu que muitas vezes o funcionário digita um código inválido o que acaba causando erros no programa. Ele ficou sabendo que você está fazendo a disciplina e resolveu pedir ajuda.

Sabendo que os produtos da Padaria têm códigos inteiros e que os códigos válidos são todos os valores entre um limite mínimo e máximo (ex: entre 100 e 200), incluindo os limites; crie uma função que pede ao usuário o código de um produto da padaria e garanta que o valor passado é válido.

Obs: você pode fazer isso pedindo para o usuário o códigos várias vezes até que ele digite um valor válido.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio09.py)

### Exercício 10 - Fatorial ou Fibonacci

Faça um programa que leia um número inteiro positivo n e que calcule o valor do Fatorial ou do Fibonacci deste número n. Para saber qual dos dois valores deve ser calculado, leia também uma palavra que denote qual das duas operações deve ser executada. Assuma que a grafia da palavra seguirá o seguinte formato: fatorial ou fibonacci.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio10.py)

### Exercício 11 - Números Harshad

Na matemática, um número Harshad é um número inteiro que é divisível pela soma dos seus dígitos. O número 81, por exemplo, é um número Harshad pois 8 + 1 = 9, e 81 % 9 = 0.

Escreva uma função que receba um inteiro, e retorne um valor lógico que diz se ele é um número Harshad ou não. O processamento dessa função deverá chamar outra função que receberá um inteiro e deverá retornar a soma de seus dígitos.

Utilize ambas funções em um programa que terá como entrada um número (inteiro e positivo), e deverá exibir como saída o valor lógico retornado pela função.

Dica: transforme o número em uma string para obter a soma dos dígitos.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio11.py)

### Exercício 12 - Condensação de strings

Escreva uma função que receba como parâmetro duas strings e retorne uma string formada pela condensação das duas. As strings "guitarra" e "raio" virariam "guitarraio", por exemplo. Caso não seja possível condensar as duas strings em uma só string, sua função deverá retornar a palavra "impossivel".

Essa função deverá fazer parte de um programa principal que terá como entrada duas strings, e deverá exibir como saída o retorno da função.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio12.py)

### Exercício 13 - Tiro ao alvo

Faça um programa que calcule sua probabilidade de acertar um alvo distante. Você deve receber a distância do alvo em metros, e em seguida o alvo desenhado com a seguinte convenção: "." representa espaços em branco, "#" representa um pedaço do alvo, caractere "0" indica que terminou de ler o alvo.

A probabilidade será calculada considerando a porcentagem que o alvo ocupa em relação a todo o espaço e a distância, sendo que cada metro de distância diminui 8% da chance de acerto. O cálculo da porcentagem do alvo deve ser feita através de uma função.

**Exemplo de entrada:**
```
2
....##....
..######..
##########
##########
..######..
....##....
0
```
**Exemplo de saída:**
```
51
```

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/modularizacao/exercicio13.py)