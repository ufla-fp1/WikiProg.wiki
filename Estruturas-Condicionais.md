Aqui você encontrará os exercícios resolvidos do tópico de estrutura condicional.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * Exercício 1
  * Exercício 2
  * Exercício 3
  * Exercício 4

## Introdução

No Python, a estrutura de decisão é o if. O if nada mais é do que o nosso "se". Essa estrutura também é conhecida como estrutura condicional. A instrução if tem por finalidade tomar uma decisão e efetuar um desvio no processamento, dependendo, é claro, de a condição atribuída ser verdadeira ou falsa. Sendo a condição verdadeira, será executada a instrução que estiver escrita após a instrução if. Se a instrução for falsa, serão executadas as intruções que estiverem após as instruções consideradas verdadeiras.

A sintaxe do comando de decisão é a seguinte:
```python
if expressãoA:
       #bloco de instruções 1
elif expressãoB:
       #bloco de instruções 2
else:
       #bloco de instruções 3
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