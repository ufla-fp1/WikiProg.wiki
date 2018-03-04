Aqui você encontrará os erros mais comuns no tópico de Estruturas de Repetição.

## Links rápidos
* [Erros](#erros)
  * [Declaração e uso de variáveis](#declaração-e-uso-de-variáveis)
    * [Variável utilizada sem declarar](#variável-utilizada-sem-declarar)
    * [Variável declarada dentro de uma condição que não aconteceu](#variável-declarada-dentro-de-uma-condição-que-não-aconteceu)
  * [Acessando posições inválidas em uma string](#acessando-posições-inválidas-em-uma-string)
  * [Loop infinito](#loop-infinito)
  * [Erro na definição do intervalo](#erro-na-definição-do-intervalo)
## Erros

### Declaração e uso de variáveis

#### Variável utilizada sem declarar

**Identificação do erro:** NameError: name 'nome_variavel' is not defined

**Descrição do erro:** Acontece quando se utiliza uma variável não declarada dentro do laço. 

**Exemplo de código que gera o erro:**
```python
for i in range(1, 10):
    soma += i
print(soma)
```

**Como corrigir o erro:** É necessário declarar antes da repetição todas as variáveis que serão utilizadas.

```python
soma = 0
for i in range(1, 10):
    soma += i
print(soma)
```

#### Variável declarada dentro de uma condição que não aconteceu


**Identificação do erro:** NameError: name 'nome_variavel' is not defined

**Descrição do erro:** Acontece quando se cria uma variável dentro de uma condicional/repetição. Nesse caso, pode ser que a condição não seja cumprida, e então a variável não será declarada.

**Exemplo de código que gera o erro:**
```python
# encontrar o ultimo numero par digitado
for i in range(0, 5):
    numero = int(input())
    if numero % 2 == 0:
        ultimoPar = numero
print(ultimoPar) # caso sejam digitados apenas numeros impares, o programa exibira o erro
```

**Como corrigir o erro:** É necessário declarar antes da repetição todas as variáveis que serão utilizadas, ou garantir que a variável só será utilizada se a sua condição de criação for cumprida.

```python
# encontrar o ultimo numero par digitado
existePar = False
for i in range(0, 5):
    numero = int(input())
    if numero % 2 == 0:
        ultimoPar = numero
        existePar = True
if (existePar):
    print(ultimoPar)
```

### Acessando posições inválidas em uma string

**Identificação do erro:** IndexError: string index out of range

**Descrição do erro:** Acontece quando se acessa posições invalidas dentro de uma string.

**Exemplo de código que gera o erro:**
```python
string = input()
i = 0
while (i <= len(string)):
    print(string[i])
    i += 1
```
**Como corrigir o erro:** Temos que garantir que o laço irá executar apenas a quantidade de vezes correspondente ao tamanho da string.

```python
string = input()
i = 0
while (i < len(string)):
    print(string[i])
    i += 1
```

### Loop infinito

**Identificação do erro:** Não existe uma mensagem de erro, porém o programa nunca para de executar

**Descrição do erro:** Ocorre quando as condições de saída do laço não estão sendo obedecidas, seja por uso de uma lógica errada ou por falta de algo no algoritmo.

**Exemplo de código que gera o erro: **
```python
deposito = float(input("Deposito inicial: ")) 
juros = float(input("Rendimento mensal: ")) 
mes = 1 
valorAcumulado = deposito 
while mes <= 12:     
   valorAcumulado = valorAcumulado + valorAcumulado*juros     
   print("No mes",mes,"o saldo e: %.2f" %valorAcumulado)     

print("Ao final de um ano o saldo e: %.2f" %valorAcumulado)
```
**Como corrigir o erro:** Precisamos identificar primeiramente se o problema está em uma condição de saída errada ou faltando algo no código, e então, arrumarmos. No exemplo acima, o valor da variável mes é sempre 1, e 1 é menor ou igual à 12. Logo, um loop infinito é formado.

```python
deposito = float(input("Deposito inicial: ")) 
juros = float(input("Rendimento mensal: ")) 
mes = 1 
valorAcumulado = deposito 
while mes <= 12:     
    valorAcumulado = valorAcumulado + valorAcumulado*juros     
    print("No mes",mes,"o saldo e: %.2f" %valorAcumulado)  
    mes += 1   

print("Ao final de um ano o saldo e: %.2f" %valorAcumulado)
```

### Erro na definição do intervalo

**Identificação do erro:** Não existe uma mensagem de erro, porém o programa não exibe o esperado

**Descrição do erro:** Ocorre quando é impossível iterar na sequência desejada.

**Exemplo de código que gera o erro: **
```python
# deseja-se imprimir todos os numeros de 1 a 10, em ordem decrescente
for i in range(10, 0):
    print(i)
```
**Como corrigir o erro:** Precisamos identificar se a definição do intervalo está correta, e se é possível iterar na sequência. No exemplo acima, é impossível iterar de 10 até 1 utilizando apenas dois argumentos na função range. É necessário dizer de quanto será o incremento/decremento (3º argumento).

```python
# deseja-se imprimir todos os numeros de 1 a 10, em ordem decrescente
for i in range(10, 0, -1):
    print(i)
```
