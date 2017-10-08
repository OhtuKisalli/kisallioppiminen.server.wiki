Welcome to the kisallioppiminen.server wiki!

Essentials:

```
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d
```

Cert renewal:
```
sudo certbot certonly --webroot --webroot-path=/usr/share/nginx/html -d kurssihallinta.kisallioppiminen.fi
```

Rails applications logs:
```
juhapekkam@mluukkai:~/production/kisallioppiminen.server$ docker logs -f 980272c86e50
```