Aqui você encontrará os erros mais comuns no tópico de Estruturas Condicionais.

## Links rápidos
* [Erros](#erros)
  * [Falta de ':' no final de um bloco de código](#falta-de--no-final-de-um-bloco-de-código)
  * [Trocando operadores de comparação com de atribuição](#trocando-operadores-de-comparação-com-de-atribuição)
  * [Erros na indentação](#erros-na-indentação)
    * [Falta de indentação](#falta-de-indentação)
    * [Excesso de indentação](#excesso-de-indentação)
    * [Mistura de tabs e espaços na indentação](#mistura-de-tabs-e-espaços-na-indentação)
  * [Leitura de mais/menos valores do que o esperado](#leitura-de-maismenos-valores-do-que-o-esperado)


## Erros
### Falta de ':' no final de um bloco de código

**Identificação do erro:** SyntaxError: invalid syntax

**Descrição do erro:** Algo comum de se acontecer é esquecer os dois pontos no fim de uma linha com if, elif ou else.

**Exemplo de código que gera o erro:**
```python
a = 10
b = 5
if (b != 0)
    print(a / b)
```

**Como corrigir o erro:** É necessário localizar a linha que está faltando os dois pontos e então colocá-los no final.

```python
a = 10
b = 5
if (b != 0):
    print(a / b)
```

### Trocando operadores de comparação com de atribuição

**Identificação do erro:** SyntaxError: invalid syntax

**Descrição do erro:** Erro que acontece quando se utiliza o operador de atribuição (=) ao invés do operador de igualdade (==).

**Exemplo de código que gera o erro:**
```python
numerador = int(input())
denominador = int(input())
if (denominador = 0):
    print("nao eh possivel realizar a divisao")
```

**Como corrigir o erro:** É necessário localizar a linha com o operador incorreto e corrigi-lo.

```python
numerador = int(input())
denominador = int(input())
if (denominador == 0):
    print("nao eh possivel realizar a divisao")
```

### Erros na indentação

#### Falta de indentação

**Identificação do erro:** SyntaxError:expected an indented block

**Descrição do erro:** Erro que acontece quando o bloco de código após uma estrutura condicional não possui a devida indentação (faltou indentar).

**Exemplo de código que gera o erro:**
```python
nota = int(input())
if (nota >= 60):
print("aprovado")
else:
print("reprovado")
```

**Como corrigir o erro:** É necessário localizar a linha que deveria estar indentada, e então corrigi-la para que a indentação fique correta.

```python
nota = int(input())
if (nota >= 60):
    print("aprovado")
else:
    print("reprovado")
```
#### Excesso de indentação

**Identificação do erro:** IndentationError: unexpected indent

**Descrição do erro:** Erro que acontece quando um bloco de código está indentado (quando não era para estar).

**Exemplo de código que gera o erro:**
```python
nota = int(input())
    if (nota >= 60):
    print("aprovado")
else:
    print("reprovado")
```

**Como corrigir o erro:** É necessário localizar a linha que não deveria estar indentada, e então corrigi-la.

```python
nota = int(input())
if (nota >= 60):
    print("aprovado")
else:
    print("reprovado")
```

#### Mistura de tabs e espaços na indentação

**Identificação do erro:** IndentationError: unindent does not match any outer indentation level

**Descrição do erro:** Erro que acontece quando se mistura tabs e espaços na indentação. Muito maçante de corrigir, tendo em vista que em um editor de texto as linhas parecerão normais.

**Exemplo de código que gera o erro:**
```python
# em um editor de texto, a diferenca entre as linhas sera imperceptivel
if (True):
	print("linha indentada com tab")
    print("linha indentada com espacos")
```
**Como corrigir o erro:** É um erro facilmente evitável quando se utiliza apenas uma tecla para indentar o código: ou tab, ou espaço. Para corrigir, é necessário verificar todos os trechos indentados do código, e corrigir a linha que está com indentação diferente. Um outro jeito de corrigir é retirar todas as indentações do código e depois indentar novamente utilizando tabs ou espaços. 
```python
if (True):
    print("indente o codigo utilizando apenas tabs")
    print("ou utilizando apenas espacos")
```

### Leitura de mais/menos valores do que o esperado

**Identificação do erro:** ValueError: too many/not enough values to unpack (expected numero_variaveis)

**Descrição do erro:** Erro que acontece quando se tem mais ou menos valores na entrada do que o esperado (de acordo com o número de variáveis).

**Exemplo de código que gera o erro:**
```python
# sao esperados 3 numeros inteiros
# qualquer outra quantidade de numeros gera o erro
a, b, c = map(int, input().split())
```

**Como corrigir o erro:** Reiniciamos a execução e digitamos a quantidade exata de dados esperados. 
