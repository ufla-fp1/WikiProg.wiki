Aqui você encontrará os exercícios resolvidos do tópico de operações básicas. 

## Links rápidos
* Introdução
* [Lembretes de programação](#lembretes-de-programação)
* [Exercícios](#exercícios)
  * [Exercício 1 - Caçadores](#exercício-1---caçadores)
  * [Exercício 2 - Salário](#exercício-2---salário)
  * [Exercício 3 - Loja de tintas](#exercício-3---loja-de-tintas)
  * [Exercício 4 - Dobro e triplo](#exercício-4---dobro-e-triplo)
  * [Exercício 5 - Trigonometria](#exercício-5---trigonometria)
  * [Exercício 6 - Alinhamento](#exercício-6---alinhamento)
  * [Exercício 7 - Selecionando ingredientes](#exercício-7---selecionando-ingredientes)
  * [Exercício 8 - Convertendo dias em semanas](#exercício-8---convertendo-dias-em-semanas)
  * [Exercício 9 - Aumento salarial](#exercício-9---aumento-salarial)
  * [Exercício 10 - Desenho com tartaruga](#exercício-10---desenho-com-tartaruga)
  * [Exercício 11 - Peso dimensional](#exercício-11---peso-dimensional)

## Introdução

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
## Exercícios
### Exercício 1 - Caçadores

Um grupo de caçadores resolveu caçar na floresta. No caminho de volta o grupo se deparou com uma alcateia de lobos. Escreva um programa que determine a quantidade de caçadores e a quantidade de lobos envolvidos neste encontro. Para isso, seu programa deve receber como dados de entrada apenas duas informações: a quantidade total de cabeças e a quantidade total de pés de todos os envolvidos no encontro (caçadores + lobos).

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio01.py)

### Exercício 2 - Salário

Faça um programa que pergunte quanto você ganha por hora e o número de horas trabalhadas no mês. Calcule e mostre o total do seu salário no referido mês, sabendo-se que são descontados 11% para o Imposto de Renda, 8% para o INSS e 5% para o Sindicato. Faça um programa que informe:
* Salário bruto
* Quanto pagou ao Imposto de Renda
* Quanto pagou ao INSS
* Quanto pagou ao Sindicato
* Salário líquido

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio02.py)

### Exercício 3 - Loja de tintas

Faça um programa para uma loja de tintas. O programa deverá pedir o tamanho em metros quadrados da área a ser pintada. Considere que a cobertura da tinta é de 1 litro para cada 3 metros quadrados e que a tinta é vendida em latas de 18 litros, que custam R$80,00. Informe ao usuário a quantidade de latas de tinta a serem compradas e o preço total.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio03.py)

### Exercício 4 - Dobro e triplo

Faça um programa que recebe um número N inteiro digitado pelo usuário e exibe em uma linha o dobro de N, e na linha seguinte o triplo de N.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio04.py)

### Exercício 5 - Trigonometria

**(UFPI – adaptado)** Um avião decola, percorrendo uma trajetória retilínea, formando com o solo um ângulo de 30° (suponha que a região sobrevoada pelo avião seja plana). Depois de percorrer X metros, qual é a altura atingida pelo avião? Sendo X um valor fornecido pelo usuário.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio05.py)

### Exercício 6 - Alinhamento

Faça um programa que exiba as operações abaixo de forma que os operadores aritméticos fiquem todos alinhados verticalmente e os números alinhados à direita
```python
2 * 13 = 26.0 
252 / 4 = 63.0 
3 ** 6 = 729.0 
1542 + 18 = 1560.0
```

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio06.py)

### Exercício 7 - Selecionando ingredientes

Seu Manoel pediu que você fizesse um programa para auxiliá-lo a preparar os ingredientes para fazer os pães em sua padaria. O programa deve pedir ao usuário a quantidade de pães que precisam ser feitos e a quantidade (em gramas) necessária de cada um dos ingredientes abaixo para fazer um pão.

Farinha de trigo, fermento, sal e açúcar.

Sabendo-se que os pacotes de cada ingrediente tem os tamanhos abaixo, o programa deve dizer quantos sacos de cada ingrediente precisam ser trazidos para a cozinha.

* Farinha de trigo: 10 kg
* Fermento: 100 g
* Sal: 1 kg
* Açúcar: 5 kg

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio07.py)

### Exercício 8 - Convertendo dias em semanas

Escreva um algoritmo que converta dias em semanas. A conversão deve considerar como respostas apenas semanas completas.

**Exemplo:** 22 dias são 3 semanas.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio08.py)

### Exercício 9 - Aumento salarial

Os funcionários de seu setor receberam 23,7% de aumento de salário!

Faça um programa que, a partir de um valor de salário passado pelo usuário, calcula e exibe o novo salário.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio09.py)

### Exercício 10 - Desenho com tartaruga

Faça um programa que solicite ao usuário o tamanho do lado de um quadrado e desenhe um quadrado desse tamanho usando o módulo Tartaruga.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio10.py)

### Exercício 11 - Peso dimensional

Uma determinada transportadora não gosta de transportar caixas
grandes e leves. Sendo assim, foi decidido cobrar um valor extra por estes tipos de pacote. Definiu-se uma medida chamada de peso dimensional (PD) da caixa, dada pelo volume dividido por 166. Se o PD for maior que o peso real, o preço do transporte será cobrado com base no PD.
Escreva um programa para determinar o PD de uma caixa.

[Resolução](https://github.com/ufla-fp1/WikiProg/blob/master/operacoes-basicas/exercicio11.py)

