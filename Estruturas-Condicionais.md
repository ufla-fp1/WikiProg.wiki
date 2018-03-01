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
  * [Exercício 11 - Renda salarial 2](#exercício-10---renda-salarial-2)
  * [Exercício 12 - Equação do segundo grau](#exercício-12---equação-do-segundo-grau)
  * [Exercício 13 - Definindo vencedor](#exercício-13---definindo-vencedor)
  * [Exercício 14 - Convertendo números binarios](#exercício-14---convertendo-números-binarios)
  * [Exercício 15 - Conta da copasa](#exercício-15---conta-da-copasa)
  * [Exercício 16 - Achando o culpado](#exercício-16---achando-o-culpado)
  * [Exercício 17 - Massa atômica](#exercício-17---massa-atômica)
  * [Exercício 18 - Bandeirantes](#exercício-18---bandeirantes)
  * [Exercício 19 - Cálculo das notas](#exercício-19---cálculo-das-notas)
  * [Exercício 20 - Simulando uma moeda](#exercício-20---simulando-uma-moeda)
  * [Exercício 21 - A viagem de Maria](#exercício-21---a-viagem-de-maria)
  * [Exercício 22 - Plantas do Seu João](#exercício-22---plantas-do-seu-joão)
  * [Exercício 23 - Letra A](#exercício-23---letra-a)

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

### Exercício 11 - Renda salarial 2

Faça um programa que receba o salário de uma pessoa (valor inteiro) e diga a faixa de renda dela, sabendo que: 

* Menos de R$ 1.500 => baixa renda.
* De R$ 1.500 a R$ 3.000 =>renda média.
* Acima de R$ 3.000 => alta renda

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio11.py)

### Exercício 12 - Equação do segundo grau

Faça um programa que calcule as raízes de uma equação do segundo grau. O programa deve receber os valores de a, b e c (um em cada linha), e deve exibir: 

* As duas raízes encontradas caso o delta seja maior que zero.
* Apenas um valor quando a equação tiver duas raízes reais e iguais (delta igual a zero).
* O texto “nao existem raizes” caso o delta seja menor que zero.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio12.py)

### Exercício 13 - Definindo vencedor

Em um determinado campeonato esportivo dois times disputam uma vaga através de uma série de 5 jogos, sendo que o 1º, o 3º e o 5º jogos são realizados na casa do primeiro time, já o 2º e o 4º na casa do segundo time. O organizador do campeonato decidiu automatizar a definição dos vencedores a partir de dados que são gerados em seus sistemas.

Para cada disputa de vaga os dados disponíveis são: 

* Os nomes do primeiro e do segundo time, respectivamente (um em cada linha).
* Uma sequência de cinco linhas informando o vencedor de cada jogo. Para cada linha há um “C” caso o time da casa tenha vencido, ou um “V” caso tenha sido o visitante.

A partir desses dados seu programa deve exibir o nome do time vencedor. 

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio13.py)

### Exercício 14 - Convertendo números binarios

Faça um programa que a partir de um número inteiro de cinco dígitos e formado apenas por zeros e uns (representando um número binário) calcule e exiba o número decimal correspondente.

Dica: lembre-se que um número decimal 345, nada mais é que: 3*10^2 + 4*10^1 + 5*10^0 e, de forma similar, um número binário 101 é igual a: 1*2^2 + 0*2^1 + 1*2^0.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio14.py)

### Exercício 15 - Conta da copasa

Você foi contratado pela COPASA para fazer um programa que calcula o valor que um cliente deve pagar em sua conta de água, a partir do seu consumo (em 1000 litros). Obs: o valor deve ser exibido em número decimal (normal).

Sabe-se que existe uma taxa fixa de R$ 26,89. A essa taxa são acrescentados valores que dependem da faixa de consumo do cliente, conforme abaixo:

| Faixa       | Valor por 1000L |
| ----------- | --------------- |
| 0 a 5       | R$ 1.41         |
| 5 a 10      | R$ 5.29         |
| Acima de 10 | R$ 9.98         |

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio15.py)

### Exercício 16 - Achando o culpado

Um terrível assassinato aconteceu na última noite, faça um programa para ajudar os investigadores a encontrar o culpado. Seu programa deve ler do dispositivo de entrada padrão o nome de 3 suspeitos e as respostas para cinco perguntas que um determinado detetive constatou em sua investigação. As respostas para as perguntas são apenas as palavras sim ou nao. Cada dado de entrada será fornecido em uma linha diferente.

O programa deve, ao final, exibir no dispositivo de saída padrão o nome do culpado pelo assassinato, segundo a regra a seguir: 

* Se o detetive respondeu positivamente (sim) a apenas duas questões, o culpado é o primeiro suspeito
* Entre 3 e 4 respostas positivas, o culpado é o segundo suspeito
* Se foram 5 respostas positivas, o culpado é o terceiro suspeito
* Caso contrário, seu programa deverá exibir o nome de todos os suspeitos (na ordem em que foram fornecidos).

As perguntas são:

1. A vítima recebeu uma ligação a exatamente uma semana atrás dizendo “7 dias”?
2. A vítima possui cortes e queimaduras severas causadas por um sabre de luz?
3. A causa da morte da vítima foi uma severa crise de risos?
4. A vítima faleceu durante uma cerimônia de casamento realizada em um castelo medieval?
5. Partes do corpo da vítima foram encontradas dentro de uma frigideira?

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio16.py)

### Exercício 17 - Massa atômica

Massa atômica é a média dos números de massa molecular dos isótopos de um determinado elemento químico, ponderada pela ocorrência de cada isótopo. Sabendo que o Dr. Frankenstein está fazendo uma série de experiências e que ele precisa saber o somatório e o produto entre os valores das massas atômicas de cinco elementos químicos diferentes, faça um programa para ajudá-lo nesta tarefa. Além de calcular o somatório e o produto destes valores, seu programa deve indicar também se cada um dos dois valores calculados são números pares ou ímpares.

Assuma que os valores de massa atômica fornecidos sempre serão números inteiros.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio17.py)

### Exercício 18 - Bandeirantes

Bandeirantes é a denominação dada aos sertanistas do período colonial, que, a partir do início do século XVI, penetraram nos sertões da América do Sul em busca de riquezas minerais, sobretudo o ouro e a prata.

Em um dado grupo de bandeirantes, um jogo bem simples se mostrou particularmente popular durante suas longas viagens. Tal jogo consistia em falar uma determinada cor se um dado número natural de 6 algarismos fosse um palíndromo, ou dizer uma segunda outra cor caso não fosse. Faça um programa que leia o nome de duas cores e um número natural (nesta ordem), seu programa deverá exibir o nome da primeira cor caso o número natural fornecido seja um palíndromo ou exibir o nome da segunda cor caso ele não seja um palíndromo. Cada dado de entrada será fornecido em uma linha diferente.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio18.py)

### Exercício 19 - Cálculo das notas

Faça um programa que recebe as notas de um aluno em três avaliações e também o peso de cada avaliação. Calcule a nota final do aluno e exiba na saída padrão a sua situação final (aprovado ou reprovado). Caso a nota seja maior ou igual à 60, o aluno está aprovado. Caso contrário, o aluno está reprovado.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio19.py)

### Exercício 20 - Simulando uma moeda

Faça um programa para simular o lançamento de uma moeda. Cara será representada pelo número 0 e coroa será representada pelo número 1. O programa irá gerar aleatóriamente 0 ou 1, e deverá exibir na saída em qual lado a moeda caiu. 

Dica: Utilize a função randint() da biblioteca random.
Exemplo:
```python
# importando a funcao randint()
from random import randint
# gera um numero aleatorio entre 0 e 50
x = randint(0, 50)
```

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio20.py)

### Exercício 21 - A viagem de Maria

Maria está cursando FP1 e gostaria de descansar no
próximo feriado. Como ela é muito dedicada, decidiu
que vai passear em Tiradentes se resolver 80% da lista
de exercícios. Se ela conseguir, só vai viajar se seu pai
puder pagar os custos da viagem, que é no mínimo
200,00.

Faça um programa que dado o total de exercícios, o
número de exercícios que ela resolveu e a quantidade
de dinheiro que o pai vai dar, verifica se Maria vai viajar
ou não.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio21.py)

### Exercício 22 - Plantas do Seu João

Seu João quer classificar as plantas do seu jardim e ele só
sabe reconhecer as violetas, cactos e samambaias.
Violetas e samambaias não gostam de muito sol e vão
ficar dentro de casa. Cactos vão ficar no quintal para
pegar sol direto. As outras plantas serão colocadas na
varanda da casa.
Faça um programa que leia o nome de uma planta e diga
em que parte da casa ela ficará: casa, quintal ou varanda.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio22.py)

### Exercício 23 - Letra A

Faça um programa que lê uma palavra com 5 letras (todas maiúsculas) e
responda quantas vezes a letra "A" se repete na palavra:

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/estruturas-condicionais/exercicio23.py)


