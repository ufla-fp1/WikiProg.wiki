Aqui você encontrará os erros mais comuns no tópico de Listas.

## Links rápidos
* [Erros](#erros)
  * [Posições inválidas](#posições-inválidas)
  * [Não utilizando a função list quando necessário](#não-utilizando-a-função-list-quando-necessário)

## Erros

### Posições inválidas

**Identificação do erro:** IndexError: list assignment index out of range

**Descrição do erro:** Muitas vezes usando uma estrutura de repetição para andar em uma lista, tentamos acessar posições invalidas.

**Exemplo de código que gera o erro:**

```python
lista = list(map(int, input().split()))
i = 0
while (i <= len(lista)):
    print(lista[i], end = " ")
    i += 1
print()
```

**Como corrigir o erro:** Garantimos que apenas posições validas serão utilizadas nos laços.

```python
lista = list(map(int, input().split()))
i = 0
while (i < len(lista)):
    print(lista[i], end = " ")
    i += 1
print()
```

### Não utilizando a função list quando necessário

**Identificação do erro:** Não acontece um erro que interrompe a execução, mas sim um erro de valor, sendo que ao exibir o valor da variável aparecerá o texto "<map object at...>". Isso acontece pois a variável guarda um dado do tipo map ao invés do tipo desejado (int, float, etc), o que pode causar erros de tipo/erros de lógica no decorrer da execução.

**Descrição do erro:** Ao recebermos valores de uma lista na mesma linha e esquecemos de utilizar a função list

**Exemplo de código que gera o erro:**

```python
lista = map(int, input().split())
print(lista)
```

Como corrigir o erro: Usamos a função list() antes da função map().

```python
lista = list(map(int, input().split()))
print(lista)
```