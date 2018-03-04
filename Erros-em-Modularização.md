Aqui você encontrará os erros mais comuns no tópico de Modularização.

## Links rápidos
* [Erros](#erros)
  * [Quantidade de argumentos diferente do esperado](#quantidade-de-argumentos-diferente-do-esperado)
  * [Recebendo valores em quantidades diferentes do esperado](#recebendo-valores-em-quantidades-diferentes-do-esperado)
  * [Utilizando variáveis que existem em uma função, mas não existem em outra](#utilizando-variáveis-que-existem-em-uma-função-mas-não-existem-em-outra)
  * [Comandos após um return](#comandos-após-um-return)
## Erros

### Quantidade de argumentos diferente do esperado

**Identificação do erro:** TypeError: missing required positional argument / takes positional arguments but were given

**Descrição do erro:** Esse erro acontece quando passamos mais ou menos argumentos do que o esperado para o subprograma.

**Exemplo de código que gera o erro:**
```python
def somar(a, b):
    return (a + b)
def principal():
    x, y, z = map(int, input().split())
    res = somar(x, y, z)
    print(res)
principal()
```

**Como corrigir o erro:** Deve-se passar a quantidade correta de argumentos para a função.
```python
def somar(a, b, c):
    return (a + b + c)
def principal():
    x, y, z = map(int, input().split())
    res = somar(x, y, z)
    print(res)
principal()
```
### Recebendo valores em quantidades diferentes do esperado

**Identificação do erro:** ValueError: too many/not enough values to unpack.    

**Identificação do erro:** TypeError: 'tipo_dado' object is not iterable.

**Descrição do erro:** Esse erro acontece quando passamos mais ou menos argumentos do que o esperado para o subprograma. Dependendo do tipo de dado, a mensagem de erro exibida é diferente. 

**Exemplo de códigos que geram o erro:**
```python
# primeira mensagem
def adi_mult_e_sub(a, b):
    return (a + b), (a * b),(a - b)
def principal():
    x, y = map(int, input().split())
    resAdi, resMult = adi_mult_e_sub(x, y)
principal()
```
```python
# segunda mensagem
def soma(a, b):
    return a + b
def principal():
    x, y = map(int, input().split())
    a, b = soma(x, y)
principal()
``` 

**Como corrigir o erro:** Devemos possuir a quantidade de variáveis necessária para receber os valores retornados.

```python
def adi_mult_e_sub(a, b):
    return (a + b), (a * b),(a - b)
def principal():
    x, y = map(int, input().split())
    resAdi, resMult, resSub = adi_mult_e_sub(x, y)
principal()
```
```python

def soma(a, b):
    return a + b
def principal():
    x, y = map(int, input().split())
    res = soma(x, y)
principal()
``` 

### Utilizando variáveis que existem em uma função, mas não existem em outra

**Identificação do erro:** NameError: name 'nome_variavel' is not defined

**Descrição do erro:** Ao possuirmos mais de uma função em um programa, pode acontecer de usarmos uma variável que existe em uma das funções, mas não na que estamos utilizando, ocasionando assim o erro de variável não definida. 

**Exemplo de código que gera o erro:**
```python
def soma():
    return x + y

def principal():
    x, y = map(int, input().split())
    res = soma()
    print(res)

principal()
```
**Como corrigir o erro:** É necessário garantir que as variáveis locais estejam sendo utilizadas nas devidas funções. Caso a variável venha de outra função, é necessário garantir que serão passadas por argumento ou que serão utilizadas globalmente (não recomendado).

```python
def soma(x, y):
    return x + y

def principal():
    x, y = map(int, input().split())
    res = soma(x, y)
    print(res)
principal()
```

### Comandos após um return

**Identificação do erro:** Não aparece um erro, porém todas as instruções após um return não serão executadas.

**Descrição do erro:** Ao encontrar um return dentro de uma função, o programa retorna a variável/expressão/resultado a função termina automaticamente. Logo, qualquer comando que esteja após um return não será executado.

**Exemplo de código que gera o erro:**
```python
def codigo_errado():
    return ("essa linha será executada")
    print("essa linha não será executada")

def principal():
    print(codigo_errado())

principal()
```

**Como corrigir o erro:** Muda-se o código para que não exista comandos após um return.
```python
def codigo_certo():
    print("essa linha será executada")
    return ("essa linha também será executada")

def principal():
    print(codigo_certo())

principal()
```