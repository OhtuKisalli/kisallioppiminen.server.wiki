## Managing ports on ubuntu

You need [ufw](https://help.ubuntu.com/lts/serverguide/firewall.html)
  * `sudo ufw enable`

You must allow connections to your host ubuntus port `2000`/`4444`/...
  * `sudo ufw allow 2000/tcp`

Check open ports
  * `sudo ufw status`

## Port forwarding:

http://serverfault.com/questions/238563/can-i-use-ufw-to-setup-a-port-forward

```
To have a concrete example, let's say you want to forward requests going to 80 to a server listening on port 8080.

Note that you will need to make sure port 8080 is allowed, otherwise ufw will block the requests that are redirected to 8080.

`sudo ufw allow 8080/tcp`

Add before filter section in /etc/ufw/before.rules(top of file):

*nat
:PREROUTING ACCEPT [0:0]
-A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
COMMIT

Then restart ufw.
```

Restarting:
* `sudo ufw disable`
* `sudo ufw reload`
* `sudo ufw enable`

Some ip-tables commands:
```
sudo iptables -L  -t nat -n
```
