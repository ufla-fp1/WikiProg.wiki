# Introdução

Aqui você encontrará os erros mais comuns no tópico de Operações Básicas.

# Links rápidos

# Erros

### Aspas ausentes ao final de uma string

**Identificação do erro:**  *SyntaxError: EOL while scanning string literal*    

**Descrição do erro:** *Esse erro acontece quando o interpretador tenta executar uma linha que contenha uma string mas não consegue achar o final da string (aspas simples ou duplas da string não foram fechadas).*    

**Exemplo de código que gera o erro:**

```python
print("Meu Primeiro Programa)
```

**Como corrigir o erro:** *É preciso identificar a linha onde esta faltando fechar as aspas e fechá-las. Geralmente esta linha é indicada pelo interpretador.*

```python
print("Meu Primeiro Programa")
```

### Operações indevidas com o tipo de dado

#### Exemplo 1

**Identificação do erro:** *TypeError: unsupported operand type(s) for **operador** : **tipo_dado_1** and **tipo_dado_2***    

**Descrição do erro:** *Esse erro ocorre quando tentamos realizar operações indevidas com os tipos de dado, como por exemplo, subtrair/dividir strings, ou somar/subtrair/dividir uma string em/de um inteiro.*

**Exemplos de códigos que geram o erro:**
```python
# subtraindo strings
ano_nascimento = input("Digite seu ano de nascimento: ")
ano_atual = input("Digite o ano atual: ")
idade = ano_atual - ano_nascimento
print ("Esse ano voce completa", idade, "anos")
```
```python
# dividindo uma string de um inteiro
x = int(input())
y = input()
print(x / y)
```
**Como corrigir o erro:** *É preciso procurar no código se não há valores que precisam ser convertidos na hora da operação e/ou se não há erros na leitura das variáveis. Caso não tenha, é necessário verificar se o operador foi utilizado da maneira correta, e verificar se é ou não possível realizar aquela operação.*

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

**Descrição do erro:** *Esse erro é muito parecido com o anterior. Ambos são erros de tipo, mas esse erro acontece quando a multiplicação de determinados tipos de dado por outro tipo de dado não é suportada (por exemplo, multiplicar uma string por outro tipo de dado que não seja inteiro).*

**Exemplo de código que gera o erro:**

```python
x = input()
y = input()
print(x * y)
```

**Como corrigir o erro:** *É um erro que será mais visto na disciplina com dados do tipo string. Para corrigir, é preciso procurar no código se não há valores que precisam ser convertidos na hora da multiplicação e/ou se não há erros na leitura das variáveis.*

```python
# corrigindo a entrada para que seja possivel realizar a operação
x = int(input())
y = int(input())
print(x * y)
```

### Divisão por 0

**Identificação do erro:** *ZeroDivisionError: division by zero*

**Descrição do erro:** *Esse erro ocorre quando tentamos realizar alguma divisão onde o denominador possui o valor de zero.*

**Exemplo de código que gera o erro:**
```python
a = 10
b = 0
c = a / b
print (c)
```
**Como corrigir o erro:** *Temos que garantir que nenhuma variável que será o denominador receberá um valor igual a 0 e que nenhuma divisão esteja sendo feita com denominador igual à 0.*
```python
a = 10
b = 5
c = a / b
print (c)
```

