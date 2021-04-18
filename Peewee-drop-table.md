# Peewee drop table
A tabela é eliminada com o drop_table(), método do modelo.

```python
import peewee
import datetime

db = peewee.SqliteDatabase('db.sqlite3')

class Note(peewee.Model):

    text = peewee.CharField()
    created = peewee.DateField(default=datetime.date.today)

    class Meta:

        database = db
        db_table = 'notes'


Note.drop_table()
```