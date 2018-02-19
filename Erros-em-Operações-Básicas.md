# Introdução
Aqui você encontrará os erros mais comuns no tópico de Operações Básicas.

# Links rápidos

# Erros
### ERRO: Aspas ausentes ao final de uma string
**Identificação do erro:**  *SyntaxError: EOL while scanning string literal*    
**Descrição do erro:** *Esse erro acontece quando o interpretador tenta executar uma linha que contenha uma string mas não consegue achar o final da string (aspas simples ou duplas da string não foram fechadas).*    
**Exemplo de código que gera o erro:**
```python
print("Meu Primeiro Programa)
```
**Como corrigir o erro:** É preciso identificar a linha onde esta faltando fechar as aspas e fechá-las. Geralmente esta linha é indicada pelo interpretador.
```python
print("Meu Primeiro Programa")