# Tuotantopalvelin ja Docker

### Kirjautuminen ja docker start/stop

**ssh-yhteys palvelimelle**
```
juhapekm@dhcp-asv-114:~$ 
>ssh juhapekkam@138.68.86.108
juhapekkam@138.68.86.108's password: 
Welcome to Ubuntu 16.04.1 LTS (GNU/Linux 4.4.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

68 packages can be updated.
0 updates are security updates.


*** System restart required ***
Last login: Sun Mar  5 20:17:47 2017 from 80.220.234.151
juhapekkam@mluukkai:~$
```

**Siirry projektin juureen**
```
juhapekkam@mluukkai:~$ cd ohtu-kisalli-server/kisallioppiminen.server/
```

**Kansion sisällön pitäisi näyttää suunnilleen tältä:**
```
juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ ls
Dockerfile    Gemfile~   app     config.ru                    docker-compose.production.yml  lib         public  vendor
Gemfile       README.md  bin     db                           docker-compose.staging.yml     log         spec
Gemfile.lock  Rakefile   config  docker-compose.override.yml  docker-compose.yml             open-k.iml  tmp
```

**Kokeile seuraavia docker-compose komentoja**
* `docker-compose ps`: näyttää käynnissä olevat ja stopatut containerit
* `docker-compose stop`: pysäyttää käynnissä olevat containerit
* `docker-compose start`: käynnistää pysäytetyt containerit

```
juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ docker-compose ps
            Name                          Command               State            Ports          
-----------------------------------------------------------------------------------------------
kisallioppiminenserver_db_1    docker-entrypoint.sh postgres    Up      0.0.0.0:32781->5432/tcp 
kisallioppiminenserver_web_1   bundle exec rails s -e pro ...   Up      0.0.0.0:2000->3000/tcp  

juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ docker-compose stop
Stopping kisallioppiminenserver_web_1 ... done
Stopping kisallioppiminenserver_db_1 ... done

juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ docker-compose ps
            Name                          Command               State    Ports 
------------------------------------------------------------------------------
kisallioppiminenserver_db_1    docker-entrypoint.sh postgres    Exit 0         
kisallioppiminenserver_web_1   bundle exec rails s -e pro ...   Exit 0         

juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ docker-compose start
Starting db ... done
Starting web ... done

juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ docker-compose ps
            Name                          Command               State            Ports          
-----------------------------------------------------------------------------------------------
kisallioppiminenserver_db_1    docker-entrypoint.sh postgres    Up      0.0.0.0:32782->5432/tcp 
kisallioppiminenserver_web_1   bundle exec rails s -e pro ...   Up      0.0.0.0:2000->3000/tcp
```

### Containerin sisään

Containerit
* `kisallioppiminenserver_db_1` container sisältää sovelluksemme tietokannan (postgresql)  
* `kisallioppiminenserver_web_1` container sisältää itse rails sovelluksen

Avataan `web` containerin sisällä komentorivi (bash)
```
juhapekkam@mluukkai:~/ohtu-kisalli-server/kisallioppiminen.server$ docker-compose exec web bash
root@f6b3e22bff72:/kisalliserver# 
```

Hmm.. mitäs tämä on syönyt
```
root@f6b3e22bff72:/kisalliserver# uname -or     
4.4.0-62-generic GNU/Linux
root@f6b3e22bff72:/kisalliserver# pwd
/kisalliserver
root@f6b3e22bff72:/kisalliserver# ls
Dockerfile    Gemfile~	 app	 config.ru		      docker-compose.production.yml  lib	 public  vendor
Gemfile       README.md  bin	 db			      docker-compose.staging.yml     log	 spec
Gemfile.lock  Rakefile	 config  docker-compose.override.yml  docker-compose.yml	     open-k.iml  tmp
root@f6b3e22bff72:/kisalliserver# cat docker-compose.yml
version: '2'
services:
  db:
    image: postgres:9.6
    ports:
      - "5432"
    environment:
      PGDATA: /data/postgres_db
    volumes:
      - /data/postgres_data:/data/postgres_db
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    depends_on:
      - db
root@f6b3e22bff72:/kisalliserver#
```

..containerin sisällä on siis samat tiedostot kuin palvelimella sovelluksen juuressa. Containerin linux-asennus on minimaalinen - esimerkiksi nano-editoria ei oletuksena ole vaan joudut hakemaan sen, jos haluat muokata tiedostoja. `apt-get nano`

### Rails-konsoli

Koska olemme kyseessä on rails-sovellus, haluamme avata rails-komentorivin. **Huomaa, että on erittäin tärkeä määrittää minkä rails-ympäristön konsolin haluat avata!**
```
root@f6b3e22bff72:/kisalliserver# RAILS_ENV=production rails c
/usr/local/bundle/gems/activesupport-5.0.1/lib/active_support/xml_mini.rb:51: warning: constant ::Fixnum is deprecated
/usr/local/bundle/gems/activesupport-5.0.1/lib/active_support/xml_mini.rb:52: warning: constant ::Bignum is deprecated
/usr/local/bundle/gems/activesupport-5.0.1/lib/active_support/core_ext/numeric/conversions.rb:138: warning: constant ::Fixnum is deprecated
/usr/local/bundle/gems/activejob-5.0.1/lib/active_job/arguments.rb:38: warning: constant ::Fixnum is deprecated
/usr/local/bundle/gems/activejob-5.0.1/lib/active_job/arguments.rb:38: warning: constant ::Bignum is deprecated
Running via Spring preloader in process 42
Loading production environment (Rails 5.0.1)
irb(main):001:0>
```

Komentorivi auki! Kokeillaan..
```
irb(main):001:0> User 
=> User (call 'User.connection' to establish a connection)
irb(main):002:0> User.connection
=> #<ActiveRecord::ConnectionAdapters::PostgreSQLAdapter:0x0000000380bda0 @transaction_manager=#<ActiveRecord::ConnectionAdapters::TransactionManager:0x00000003d75a98 @stack=[], @connection=#<ActiveRecord::ConnectionAdapters::PostgreSQLAdapter:0x0000000380bda0 ...>>, @query_cache={}, @query_cache_enabled=false, @connection=#<PG::Connection:0x00000003e557d8>, @owner=#<Thread:0x00000001f53808 run>, @instrumenter=#<ActiveSupport::Notifications::Instrumenter:0x00000003e577b8 @id="902f72993ea1b4ea6136", 
....
<Proc:0x00000004097168@/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/type/type_map.rb:30>, 30=>#<Proc:0x00000004095a20@/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/type/type_map.rb:30>}, @cache=#<Concurrent::Map:0x00000003edb9a0 entries=0 default_proc=#<Proc:0x00000003edb928@/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/type/type_map.rb:8>>>, @use_insert_returning=true>
irb(main):003:0> User.first
  User Load (10.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT $1  [["LIMIT", 1]]
=> #<User id: 2, username: nil, name: nil, created_at: "2017-03-02 13:23:28", updated_at: "2017-03-02 13:23:28", email: "o2@e.e", provider: nil, uid: nil, first_name: "Mr.", last_name: "Garrison">
irb(main):004:0>
```

Toimii! Poistu rails-konsolista komennolla `exit`. Päädyt takaisin containerin komentoriville. Poistu takaisin palvelimen komentoriville komennolla `exit`.

### Lisää Docker komentoja

* `docker-compose down`: pysäyttää ja poistaa containerit
* `docker-compose build`: buildaa sovellus lähdekoodista. Erityisen tärkeä, kun konfiguraatiohin on tehty muutoksia. 
* `docker-compose up`: käynnistää containerit jotka määritelty `docker-compose.yml` tiedostossa
* **TÄRKEÄÄ**: sovelluksellemme on määritelty useita ympäristöjä (development / staging / production)
  * Ympäristöt on määritelty `docker-compose.yml` tiedostoa tarkentavissa ympäristökohtaisissa konfiguraatio-tiedostoissa
  * Käynnistä sovellus tuotantoasetuksissa seuraavasti

```
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d
```

* Selitys:    
  * `-f` käskee käyttämään tiettyä config-tiedostoa
  * Luetaan ensin yleiset asetukset, sitten ympäristökohtaiset &rarr; järjestys komennossa
  * `-d` käynnistää sovelluksen "hiljaisesti", jolloin nykyinen terminaali-ikkuna jää käyttöösi

## Tuotantoasetuksia

`config/secrets.yml` ja `config/initializers/devise.rb` käyttävät Railsin secret_key_basea:

```
#config/secrets.yml
...
# Do not keep production secrets in the repository,
# instead read values from the environment.
production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```

```
#config/initializers/devise.rb
...
# The secret key used by Devise. Devise uses this key to generate
# random tokens. Changing this key will render invalid all existing
# confirmation, reset password and unlock tokens in the database.
# Devise will use the `secret_key_base` as its `secret_key`
# by default. You can change it below and use your own secret key.
config.secret_key = '<% ENV["SECRET_KEY_BASE"] &>'
...
```

Secret_key_base on asetettu projektin juuressa tiedostossa `.env.production`
```
SECRET_KEY_BASE='508...'
```

Jos secret_key_basea ei ole asetettu, tulee virheilmoitus, kun yrittää käynnistää containerit. Virheilmoitus on pitkä, mutta asia löytyy scrollailemalla. Virheilmoituksessa on myös suoraan annettu secret_key_base jonka voi copypastettaa `.env.production` tiedostoon.

Docker-compose osaa lukea env-variablet tästä tiedostosta .yml-configuraation avulla:
```
#docker-compose.production.yml
version: '2'
services:
  web:
    build: .
    command: bundle exec rails s -e production -p 3000 -b '0.0.0.0'
    ports:
      - "2000:3000"
    env_file:
      - .env.production
```
