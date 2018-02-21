Aqui você encontrará os erros mais comuns no tópico de Operações Básicas.

## Links rápidos
* [Erros](#erros)
  * [Aspas ausentes no final de uma string](#aspas-ausentes-ao-final-de-uma-string)
  * [Operações indevidas com o tipo de dado](#operações-indevidas-com-o-tipo-de-dado)
    * [Exemplo 1](#exemplo-1)
    * [Exemplo 2](#exemplo-2)
  * [Variável não definida](#variável-não-definida)
  * [Acessando posições inválidas em uma string](#acessando-posições-inválidas-em-uma-string)
  * [Indentação indevida](#indentação-indevida)
  * [Erros de sintaxe](#erros-de-sintaxe)
  * [Erros matemáticos](#erros-matemáticos)
    * [Divisão por 0](#divisão-por-0)
    * [Valores indefinidos](#valores-indefinidos)

## Erros

### Aspas ausentes no final de uma string

**Identificação do erro:**  *SyntaxError: EOL while scanning string literal*

**Descrição do erro:** Esse erro acontece quando o interpretador tenta executar uma linha que contenha uma string mas não consegue achar o final da string (aspas simples ou duplas da string não foram fechadas).

**Exemplo de código que gera o erro:**

```python
print("Meu Primeiro Programa)
```

**Como corrigir o erro:** É preciso identificar a linha onde esta faltando fechar as aspas e fechá-las. Geralmente esta linha é indicada pelo interpretador.

```python
print("Meu Primeiro Programa")
```

### Operações indevidas com o tipo de dado

#### Exemplo 1

**Identificação do erro:** *TypeError: unsupported operand type(s) for **operador** : **tipo_dado_1** and **tipo_dado_2***    

**Descrição do erro:** Esse erro ocorre quando tentamos realizar operações indevidas com os tipos de dados, como por exemplo, subtrair/dividir strings, ou somar/subtrair/dividir uma string em/de um inteiro.

**Exemplos de códigos que geram o erro:**
```python
# subtraindo strings
ano_nascimento = input("Digite seu ano de nascimento: ")
ano_atual = input("Digite o ano atual: ")
idade = ano_atual - ano_nascimento
print ("Esse ano voce completa", idade, "anos")
```
```python
# dividindo uma string por um inteiro
x = int(input())
y = input()
print(x / y)
```
**Como corrigir o erro:** É preciso procurar no código se não há valores que precisam ser convertidos na hora da operação e/ou se não há erros na leitura das variáveis. Caso não tenha, é necessário verificar se o operador foi utilizado da maneira correta, e verificar se é ou não possível realizar aquela operação.

```python
# corrigindo a entrada para que seja possivel realizar a subtracao
ano_nascimento = int(input("Digite seu ano de nascimento: "))
ano_atual = int(input("Digite o ano atual: "))
idade = ano_atual - ano_nascimento
print ("Esse ano voce completa", idade, "anos")
```
```python
# corrigindo a entrada para que seja possivel realizar a divisao
x = int(input())
y = int(input())
print(x / y)
```
#### Exemplo 2

**Identificação do erro:** *TypeError: can't multiply sequence by non-int of type **tipo_dado***

**Descrição do erro:** Esse erro é muito parecido com o anterior. Ambos são erros de tipo, mas esse erro acontece quando a multiplicação de determinados tipos de dados por outro tipo de dado não é suportada (por exemplo, multiplicar uma string por outro tipo de dado que não seja inteiro).

**Exemplo de código que gera o erro:**

```python
x = input()
y = input()
print(x * y)
```

**Como corrigir o erro:** É preciso procurar no código se não há valores que precisam ser convertidos na hora da multiplicação e/ou se não há erros na leitura das variáveis.

```python
# corrigindo a entrada para que seja possivel realizar a operação
x = int(input())
y = int(input())
print(x * y)
```

Uma outra maneira de corrigir o programa seria da seguinte forma:

```python
x = input()
y = int(input())
print(x * y)
```

Nesse exemplo, o programa não exibiria o resultado da multiplicação de x (uma string) por y (um inteiro), mas sim exibiria a string x repetida y vezes. Logo, se a string x for a palavra "teste" e o inteiro y for o número 3, a saída do programa seria "testetesteteste".

### Variável não definida

**Identificação do erro:** *NameError: name 'nome_variavel' is not defined*

**Descrição do erro:** Este erro acontece quando em alguma parte do programa é solicitado o uso de uma variável que não foi previamente definida. Também pode acontecer quando se escreve alguma função da linguagem de maneira incorreta.

**Exemplo de códigos que geram o erro:** 
```python
a = 10
c = a / b
print(c)
```
```python
a = 10
b = 20
c = a + b
prinf(c)
```
**Como corrigir o erro:** É necessário definir um valor para a variável antes de utiliza-lá em alguma parte do algoritmo. Quando acontece por erro de escrita, é necessário corrigir o erro.
```python
a = 10
b = 5
c = a / b
print(c)
```
```python
a = 10
b = 20
c = a + b
print(c)
```
### Acessando posições inválidas em uma string

**Identificação do erro:** *IndexError: string index out of range*

**Descrição do erro:** Erro que acontece quando se tenta acessar uma posição indevida de uma string. 

**Exemplo de código que gera o erro:**
```python
string = "UFLA"
print(s[4])
```
**Como corrigir o erro:** Temos que garantir que as posições acessadas pertençam à string. Em uma string, as posições (positivas) sempre vão de 0 até o tamanho - 1. Logo, as posições válidas da string "UFLA" são 0, 1, 2 e 3.
```python
string = "UFLA"
print(s[3]) # valores possíveis de 0 à 3
```

### Indentação indevida

**Identificação do erro:** *IndentationError: unexpected indent*

**Descrição do erro:** Este erro ocorre quando alguma linha do código possui uma indentação indevida, ou seja, a linha esta avançada (por espaço ou tab) ou recuada em relação às outras.

**Exemplo de código que gera o erro:**
```python
n1 = int(input())
n2 = int(input())
n3 = int(input())
n4 = int(input())
 soma1 = n1 + n2
soma2 = n3 + n4
prod_final = soma1*soma2
print(prod_final)
```
**Como corrigir o erro:** Ao identificar a linha que está com a identação indevida, devemos alinhar ela as demais linhas do algoritmo.
```python
n1 = int(input())
n2 = int(input())
n3 = int(input())
n4 = int(input())
soma1 = n1 + n2
soma2 = n3 + n4
prod_final = soma1*soma2
print(prod_final)
```
### Erros de sintaxe
**Identificação do erro:** *SyntaxError: invalid syntax*

**Descrição do erro:** Este erro acontece quando a sintaxe da linguagem não é obedecida ou quando o interpretador não consegue "entender" a linha de código. Pode ocorrer por diversos motivos: excesso/falta de parênteses, erros de digitação, erro nos argumentos, etc.

**Exemplos de códigos que geram o erro:**
```python
print("erro por excesso de parenteses"))
```
```python
print("erro por falta de parenteses"
```
```python
print(5 + 3 "erro nos argumentos")
```
**Como corrigir o erro:** É necessário procurar na linha que o interpretador acusa o erro se não há alguma coisa com a sintaxe inválida, como por exemplo a falta de um parêntese. É muito comum também que o erro esteja em linhas anteriores.
```python
print("sem erro por excesso de parenteses")
```
```python
print("sem erro por falta de parenteses")
```
```python
print(5 + 3, "sem erro nos argumentos")
```

### Erros matemáticos

#### Divisão por 0

**Identificação do erro:** *ZeroDivisionError: division by zero*

**Descrição do erro:** Esse erro ocorre quando tentamos realizar alguma divisão onde o denominador possui o valor de zero.

**Exemplo de código que gera o erro:**
```python
a = 10
b = 0
c = a / b
print (c)
```
**Como corrigir o erro:** Temos que garantir que nenhuma variável que será o denominador receberá um valor igual a 0 e que nenhuma divisão esteja sendo feita com denominador igual à 0.
```python
a = 10
b = 5
c = a / b
print (c)
```

#### Valores indefinidos

**Identificação do erro:** *ValueError: math domain error*

**Descrição do erro:** Ocorre quando se tenta realizar operações "impossíveis" na matemática, como por exemplo o logaritmo de um número menor ou igual à 0, ou então a raiz quadrada de algum número negativo.

**Exemplos de códigos que geram o erro:**
```python
from math import sqrt
print(sqrt(-2))
```
```python
from math import log
print(log(0))
```

**Como corrigir o erro:** É necessário garantir que todas as operações feitas no programa sejam válidas matemáticamente.
```python
from math import sqrt
print(sqrt(2))
```
```python
from math import log
print(log(10))
```
