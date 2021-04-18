# Welcome to the Peewee ORM wiki!
Peewee é um ORM simples e pequeno. Possui poucos (mas expressivos) conceitos, tornando-o fácil de aprender
e intuitivo de usar.

* Licença MIT
* Versão atual: 3.14.4
* 11 anos de história (22/12/2010)
---
* a small, expressive ORM
* python 2.7+ and 3.4+ (developed with 3.6)
* supports sqlite, mysql, postgresql and cockroachdb

> Mapeamento Objeto Relacional (ORM) é uma técnica de acessar um banco de dados relacional a partir
> de uma linguagem orientada a objetos. É uma abstração da API do banco de dados Python.

## O que torna o Peewee um ORM útil?

Peewee pode ser uma biblioteca mais fácil de entender do que SQLAlchemy e outros ORMs. Ele foi projetado para ser mais 
fácil de hackear e entender, semelhante ao Bottle, que é uma estrutura da ‘web’ menor em comparação
com a estrutura abrangente do Django. Se você está apenas começando com o desenvolvimento ‘web’, pode valer a pena 
usar o Peewee para seu mapeamento e operações de banco de dados, especialmente se você usar um microframework
como Flask, Bottle, FastApi entre outros.

O Peewee pode ser usado com praticamente qualquer framework ‘web’ (Embora usá-lo com Django seja atualmente 
complicado devido ao seu acoplamento ORM embutido) ou sem um framework ‘web’. No último caso, o Peewee é bom para
extrair dados de um banco de dados relacional em um script ou bloco de notas Jupyter.

Qualquer um dos back-ends de banco de dados relacionais comuns, como PostgreSQL, MySQL, CockroachDB e SQLite, são suportados, 
embora um ‘driver’ de banco de dados ainda seja necessário.

## Peewee field types

Os tipos de campo em um modelo Peewee definem o tipo de armazenamento do modelo. Eles são convertidos para
os tipos de coluna do banco de dados correspondentes.

Esta tabela lista os tipos de campo Peewee e os tipos de coluna SQLite, PostgreSQL e MySQL correspondentes. 

Field type      | SQLite   | PostgreSQl | MySQL
----------------|----------|------------|---------
CharField       | varchar  | varchar    | varchar
TextField       | text     | text       | longtext
DateTimeField   | datetime | timestamp  | datetime
IntegerField    | integer  | integer    | integer
BooleanField    | smallint | boolean    | bool
FloatField      | real     | real       | real
DoubleField     | real     | double     | double
BigIntegerField | integer  | bigint     | bigint
DecimalField    | decimal  | numeric    | numeric
PrimaryKeyField | integer  | serial     | integer
ForeignKeyField | integer  | integer    | integer
DateField       | date     | date       | date
TimeField       | time     | time       | time

### Quando dev optar pelo peewee

- MVCs
- Microsserviços
- Projetos pequenos
- Quando você precisar de simplicidade
- O SQLAlchemy é muito grande
- FAAS
