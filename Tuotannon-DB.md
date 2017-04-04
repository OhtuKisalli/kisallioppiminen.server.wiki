## Tuotantopalvelimen tietokannasta

Erikoista:
* Tuotantopalvelimella ei ole postgressiä asennettuna
* Kanta toimii containerin sisältä
* Data on kuitenkin palvelimella kansiossa `/data/postgres_data`

Miten avataan `psql`?
* Containerit pitää olla käynnissä:

```
juhapekkam@mluukkai:~/production/kisallioppiminen.server$ docker-compose ps
            Name                          Command               State            Ports          
-----------------------------------------------------------------------------------------------
kisallioppiminenserver_db_1    docker-entrypoint.sh postgres    Up      0.0.0.0:32787->5432/tcp 
kisallioppiminenserver_web_1   bundle exec rails s -e pro ...   Up      0.0.0.0:2000->3000/tcp  
```

* Avaa database containeriin shell
 ```
juhapekkam@mluukkai:~/production/kisallioppiminen.server$ docker-compose exec db bash
```
* Vaihda käyttäjäksi postgres
 ```
root@3efbe7a7d886:/# su - postgres
No directory, logging in with HOME=/
```
* Avaa `psql`

```
$ psql
psql (9.6.2)
Type "help" for help.
```

* Katso tietokantoja, yhdistä, selaa tauluja yms.

```
postgres=# \l 
                                 List of databases
    Name    |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges   
------------+----------+----------+------------+------------+-----------------------
 myapp_prod | postgres | UTF8     | en_US.utf8 | en_US.utf8 | 
 postgres   | postgres | UTF8     | en_US.utf8 | en_US.utf8 | 
 template0  | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
            |          |          |            |            | postgres=CTc/postgres
 template1  | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
            |          |          |            |            | postgres=CTc/postgres
(4 rows)

postgres=# \connect myapp_prod
You are now connected to database "myapp_prod" as user "postgres".
myapp_prod=# \dt
                List of relations
 Schema |         Name         | Type  |  Owner   
--------+----------------------+-------+----------
 public | ar_internal_metadata | table | postgres
 public | attendances          | table | postgres
 public | courses              | table | postgres
 public | exerciselists        | table | postgres
 public | exercises            | table | postgres
 public | schedules            | table | postgres
 public | schema_migrations    | table | postgres
 public | teachings            | table | postgres
 public | users                | table | postgres
(9 rows)

myapp_prod=# 
```