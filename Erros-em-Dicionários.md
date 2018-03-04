Aqui você encontrará os erros mais comuns no tópico de Dicionários.

## Links rápidos
* [Erros](#erros)
  * [Chaves inválidas](#chaves-inválidas)

## Erros

### Chaves inválidas

**Identificação do erro:** KeyError : 'nome_chave'

**Descrição do erro:** Esse erro acontece quando tentamos acessar o dicionario com alguma chave inexistente.

**Exemplo de código que gera o erro:**

```python
meus_dados = {"nome": "Maria", "sobrenome":"Alves", "profissao":"Estudante"}
print (meus_dados["nome"])
print (meus_dados["idade"])
```
**Como corrigir o erro:** Só podemos utilizar o valor das chaves que já existem no dicionário. Como a chave idade não existe, o programa exibe o erro. Para corrigir, é necessário adicionar a chave ao dicionário antes da utilização.

```python
meus_dados = {"nome": "Maria", "sobrenome":"Alves", "profissao":"Estudante"}
meus_dados["idade"] = 16
print (meus_dados["nome"])
print (meus_dados["idade"])
```