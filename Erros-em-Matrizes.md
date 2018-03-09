Aqui você encontrará os erros mais comuns no tópico de Matrizes.

## Links rápidos
* [Erros](#erros)
  * [Matriz "viciada"](#matriz-viciada)

## Erros
### Matriz "viciada"

**Identificação do erro:** Não é um erro que aborta a execução, logo o programa executará normalmente. Porém, os dados salvos na matriz virão incorretos.

**Descrição do erro:** Acontece quando não se declara uma matriz corretamente. Todas as linhas da matriz serão iguais à ultima linha lida.

**Exemplo de código que gera o erro:**
```python
# para utilizar números aleatórios
from random import randint
# criando uma matriz de maneira não usual
matriz = [[0] * 5] * 5
# preenchendo a matriz com números aleatórios
for i in range(5):
    for j in range(5):
        matriz[i][j] = randint(1, 1000)
# exibindo a matriz
print(matriz)
```

**Como corrigir o erro:** O erro vai estar na sua declaração da matriz. No exemplo acima, foi utilizada uma declaração não usual e "errada" (matriz = [[0] * 5] * 5) para exibir o que acontece na hora da execução. O jeito mais fácil de evitar o erro é utilizar a maneira ensinada durante as aulas.
```python
# para utilizar números aleatórios
from random import randint
# criando uma matriz 
matriz = [0] * 5
for i in range(5):
    matriz[i] = [0] * 5
# preenchendo a matriz com números aleatórios
for i in range(5):
    for j in range(5):
        matriz[i][j] = randint(1, 1000)
# exibindo a matriz
print(matriz)
```