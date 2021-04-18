# Peewee insert_many
O insert_many() é o método que permite fazer criações em massa.
```python
pessoas = [
	{'nome': 'augusto', 'email': 'augusto@email', 'idade': 1, 'senha': '123'},
	{'nome': 'flavio', 'email': 'flavio@email', 'idade': 1, 'senha': '123'},
	{'nome': 'dora', 'email': 'dora@email', 'idade': 1, 'senha': '123'},
]


with db.atomic():

    Pessoa.insert_many(pessoas).execute()
```
O exemplo de código recria a tabela pessoa em uma operação de criação em massa.
```python
pessoas = [
	{'nome': 'augusto', 'email': 'augusto@email', 'idade': 1, 'senha': '123'},
	{'nome': 'flavio', 'email': 'flavio@email', 'idade': 1, 'senha': '123'},
	{'nome': 'dora', 'email': 'dora@email', 'idade': 1, 'senha': '123'},
]
```
Definimos os dados em uma lista de dicionários.

Poderia ser um json ou um arquivo scv.

```python
with db.atomic():

    Pessoa.insert_many(pessoas).execute()
```
Executamos a operação em massa. O atomic()método coloca a operação em massa em uma transação.