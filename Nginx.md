Teemun konffit:
https://github.com/ultra-hyper-storm-ohtuprojekti/grappa-backend/blob/master/setup/grappa.cs.helsinki.fi

## Nginx configit

### Nginx asennus

https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04

```
sudo apt-get update
sudo apt-get install nginx
```

### Tiedostojen luominen

* Luo tiedosto `kisalli` kansioon `/etc/nginx/sites-available/`
* Tiedoston sisältö:

```
server {
  listen 80;

  location / {
    proxy_pass http://127.0.0.1:2000;
    #better performance with newer http
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

* Pitäisi näyttää tältä:

```
juhapekkam@mluukkai:/etc/nginx$ ls
conf.d          koi-utf     nginx.conf    sites-available  uwsgi_params
fastcgi.conf    koi-win     proxy_params  sites-enabled    win-utf
fastcgi_params  mime.types  scgi_params   snippet
```

* config tiedosto oikeassa paikassa:

```
juhapekkam@mluukkai:/etc/nginx$ ls sites-available/
default  kisalli
```

* Sites-enabled kansioon symbolinen linkki config tiedostoon
  * Luodaan näin:

```
sudo ln -s /etc/nginx/sites-available/kisalli /etc/nginx/sites-enabled/kisalli
```

  * Näyttää tältä:
 
```
juhapekkam@mluukkai:/etc/nginx$ ls -la sites-enabled/
total 8
drwxr-xr-x 2 root root 4096 Apr  5 15:29 .
drwxr-xr-x 6 root root 4096 Apr  4 21:31 ..
lrwxrwxrwx 1 root root   34 Apr  5 15:28 kisalli -> /etc/nginx/sites-available/kisalli
```

### Nginx uudelleen käynnistys

```
sudo service nginx restart
```