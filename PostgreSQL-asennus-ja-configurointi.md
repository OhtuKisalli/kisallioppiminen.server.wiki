## Database installation and configuration
* PostgreSQL (At least version 9.3) necessary
* Database settings can be found in /config/database.yml
1) Install PostgreSQL
* `sudo apt-get update`
* `sudo apt-get install postgresql postgresql-contrib libpq-dev`
2) Create Database User kisalli
* `sudo -u postgres createuser -s kisalli`
* `sudo -u postgres psql`
* `\password kisalli`
* `Enter new password: kisalli`
* `Enter it again: kisalli`
* `\q`
3) Setup kisallioppiminen.server database
* `rake db:create`
* `rake db:setup`
