# Peewee select all instances
O método **select()** é usado para recuperar instâncias dos modelos definidos.
```python
import peewee
import datetime

db = peewee.SqliteDatabase('db.sqlite3')

class Nota(peewee.Model):

    text = peewee.CharField()
    created = peewee.DateField(default=datetime.date.today)

    class Meta:

        database = db
        db_table = 'nota'


notas = Nota.select()

for nota in notas:
    print('{} on {}'.format(nota.text, nota.created))
```

O exemplo busca e exibe todas as instâncias de Nota.
```python
notas = NOta.select()
```
O método **select()** cria uma consulta **SELECT**. Se nenhum campo for fornecido explicitamente, a consulta, por padrão, selecionará todos os campos definidos no modelo.