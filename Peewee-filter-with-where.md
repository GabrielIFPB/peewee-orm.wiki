# Peewee filter with where
O método **where()** pode filtrar dados com base em uma determinada condição.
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


notas = Nota.select().where(Nota.id > 3)

for nota in notas:
    print('{} {} on {}'.format(nota.id, nota.text, nota.created))
```
O exemplo recupera todas as linhas com Id maior que três.
```python
notas = Nota.select().where(Nota.id > 3)
```
Os métodos **where()** aplica uma condição de filtragem na consulta.