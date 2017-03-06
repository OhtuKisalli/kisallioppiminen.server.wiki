### Tuotanto repon cloonaaminen

Kloonaa tuotanto repo itsellesi paikallisesti
```
git clone git@github.com:beta-kisallioppiminen/server-kisallioppiminen.git
```

Aseta repolle remote (development repo)
```
git remote add development git@github.com:OhtuKisalli/kisallioppiminen.server.git
```

> development on tässä itse annettu nimi


Aseta tuotantorepo träkkäämään development repon release branchia
```
git fetch development
git branch -u development/release master
```

Voit pullata uudet toiminnallisuudet release branchistä helposti
```
git pull
```

### Hyödyt

Tuotantoversion klooni aina omalla koneella  
&rarr; voit tehdä hotfixin omalla koneella, testata sen ajamalla lokaalisti ja viedä tuotantoon pushaamalla githubiin (ja pullaamalla serveriltä)
