### Peewee model definition

No exemplo abaixo criamos uma tabela de banco de dados simples.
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


Note.create_table()

note1 = Note.create(text='Fui ao cinema')
note1.save()

note2 = Note.create(text='Me exercitei pela manhã',
        created=datetime.date(2021, 10, 20))
note2.save()

note3 = Note.create(text='Indo trabalhar no meu projeto',
        created=datetime.date(2021, 10, 22))
note3.save()

note4 = Note.create(text='Assistir um filme')
note4.save()
```

O exemplo cria uma tabela de banco de dados de notas em SQLite. 

```python
db = peewee.SqliteDatabase('db.sqlite3')
```

Iniciamos um banco de dados SQLite db.sqlite3. Isso cria um arquivo test.db no sistema de arquivos.

```python
class Note(peewee.Model):
...
```

Definimos um modelo de banco de dados denominado Note. Os modelos Peewee herdam de peewee.Model.

```python
text = peewee.CharField()
created = peewee.DateField(default=datetime.date.today)
```

Especificamos os campos do modelo. Temos um CharField e um DateField. CharField é uma classe de campo para
armazenar strings. DateField é uma classe de campo para armazenamento de datas. Leva um valor padrão se não for especificado.

```python
class Meta:
    database = db
    db_table = 'notes'
```

Na classe Meta, definimos a referência ao banco de dados e o nome da tabela do banco de dados. 

```python
Note.create_table()
```

A tabela é criada a partir de um modelo com create_table ().

```python
note1 = Note.create(text='Fui ao cinema')
note1.save()
```
Criamos e salvamos uma nova instância.

# Projeto

O projeto foi feito com Python 3.8.

O objetivo é criar um sistema de notas, cada pessoa vai poder criar um grupo de notas.

Vamos precisar criar 3 tabelas:
- Pessoa
- Grupo
- Notas

### Criando tabelas

Existem 3 formas de criar tabelas com Peewee.

- Tabela
    - tabela.create_table()
- db
    - db.create_tables([A, B, C])
- Migração
    - playhouse
    - form playhouse import migrate, SchemaMigrator
