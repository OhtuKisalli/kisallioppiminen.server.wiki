### Railsin consolen saa auki kirjoittamalla ohjelman juuressa (eli siellä missä ohjelman koodi) komennon `rails console` ja kiinni komennolla `exit`

### Admin-oikeuksien asettaminen

`user = User.where(email: "bruce.wayne@batman.net").first`
Vastauksena on kyseisen userin tiedot tai `nil` jos ei käyttäjää löydy.

`user.admin = true`
Asetetaan admin-muuttujaksi `true` eli käyttäjä on admin

`user.save`
Tallennetaan tiedot tietokantaan. Ilman tallentamista vain user-olion tiedot muuttuvat, ei tietokannan sisältö.

### Admin-oikeuksien poistaminen

`user = User.where(email: "bruce.wayne@batman.net").first`

`user.admin = false`

`user.save`

### Adminien listaus

`admins = User.where(admin: true)`

Tuloksena on lista, vaikka löytyisikin vain yksin admin. Yksittäisen adminin saa muuttujaan esimerkiksi komennoilla

`admin = admins[0]`

`admin = admins[1]`

`admin = admins.first`

`admin = admins.third`

`admin = admins.last`
