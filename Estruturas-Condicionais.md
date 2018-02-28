Aqui você encontrará os exercícios resolvidos do tópico de estrutura condicional.

## Links Rápidos

* [Introdução](#introdução)
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Calculo de consumo](#exercício-1---calculo-de-consumo)
  * [Exercício 2 - Valor de um produto](#exercício-2---valor-de-um-produto)
  * [Exercício 3 - Empréstimo bancário](#exercício-3---empréstimo-bancário)
  * [Exercício 4 - Divisível por 3 ou 7](#exercício-4---divisível-por-3-ou-7)
  * [Exercício 5 - Ano bissexto](#exercício-5---ano-bissexto)
  * [Exercício 6 - Cálculos matemáticos](#exercício-6---cálculos-matemáticos)
  * [Exercício 7 - Ordem crescente](#exercício-7---ordem-crescente)
  * [Exercício 8 - Maior número](#exercício-8---maior-número)
  * [Exercício 9 - Maior de idade](#exercício-9---maior-de-idade)
  * [Exercício 10 - Renda salarial](#exercício-10---renda-salarial)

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

## Exercícios

### Exercício 1 - Calculo de consumo
Escreva um programa que leia a distância em Km e a quantidade de litros de gasolina consumidos por um carro em um percurso qualquer. Calcule o consumo em Km/l e escreva uma mensagem de acordo com a relação abaixo:

| Consumo (Km/l) | Mensagem       |
| -------------- | -------------- |
| Menor do que 8 | Venda o carro! |
| Entre 8 e 14   | Economico!     |
| Maior que 14 | Super economico! |

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio01.py)

### Exercício 2 - Valor de um produto
Escreva um programa que leia a categoria de um produto e determine o preço do mesmo pela tabela abaixo:

| Categoria | Preço (R$) |
| --------- | ---------- |
| 1         | 10,00      |
| 2         | 18,00      |
| 3         | 23,00      |
| 4         | 26,00      |

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio02.py)

### Exercício 3 - Empréstimo bancário

Escreva um programa para aprovar o empréstimo bancário para compra de uma casa. O programa deve perguntar o valor da casa a comprar, o salário e a quantidade de anos a pagar. O valor da prestação mensal não pode ser superior a 30% do salário.

Calcule o valor da prestação como sendo o valor da casa a comprar dividido pelo número de meses a pagar.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio03.py)

### Exercício 4 - Divisível por 3 ou 7

Escreva um programa para informar se um dado número inteiro é divisível por 7 ou por 3. Não é necessário indicar por qual dos dois números a entrada é divisível, seu programa deve apenas informar se é divisível ou não. Caso não seja divisível por nenhum deles, escreva uma mensagem informando esta conclusão.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio04.py)

### Exercício 5 - Ano bissexto

Escreva um programa que informe se um determinado ano é bissexto ou não.

Obs.: Um ano é bissexto se ele for divisível por 400 ou se ele for divisível por 4 e não por 100.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio05.py)

### Exercício 6 - Cálculos matemáticos

Escreva um programa em que leia cinco números inteiros e calcule:

* a soma dos cinco valores,
* e o produto dos cinco valores. 
   
Após calcular a soma e o produto, o programa ainda deverá informar se cada um destes resultados gera um valor par ou ímpar.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio06.py)

### Exercício 7 - Ordem crescente

Escreva um programa que dado três números inteiros quaisquer, exiba uma mensagem informando os mesmos números lidos, porém em ordem crescente.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio07.py)

### Exercício 8 - Maior número

Faça um programa que dados três números inteiros fornecidos pelo usuário exiba qual é o maior deles.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio08.py)

### Exercício 9 - Maior de idade

Faça um programa que dada a idade de uma pessoa diga se ela pode tirar carteira de habilitação ou não.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio09.py)

### Exercício 10 - Renda salarial

Faça um programa que receba o salário de uma pessoa (valor inteiro) e diga se ela tem baixa-renda ou alta-renda (considere alta-renda a partir de R$ 1.500).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio10.py)