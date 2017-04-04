Muutos usernameen:

```
postgresql: &postgresql
  adapter: postgresql
  encoding: unicode
  database: myapp_development
  pool: 5
  username: kisalli
  password: kisalli
  host: db
```

```
postgresql: &postgresql
  adapter: postgresql
  encoding: unicode
  database: myapp_development
  pool: 5
  username: postgres
  host: db
```