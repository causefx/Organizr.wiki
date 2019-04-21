> While this page is still correct, additions and improvements are being done on [docs.organizr.app](https://docs.organizr.app/books/setup-features/page/serverauth)

# NGINX
This guide assumes that you have Organizr already running under NGINX.

Server Authentication will allow you to secure any/all location blocks, only allowing authenticated Organizr users or administrators access.

## How to create an authorization block
### Methology

To utilize the block add "auth_request /auth-$;" within your location block, where $=Organizr group_id

**Default group-numbers and its numbers**
```
0=Admin
1=Co-Admin 
2=Super User 
3=Power User 
4=User
```
**Hardcoded useful "groups"**
```
998=Logged In Users
999#=Guests
```
#### **Native install**
Place the location block under your server config like this:
```nginx
location ~ /auth-(.*) {
	internal;
	rewrite ^/auth-(.*) /api/?v1/auth&group=$1;
}
```
#### **Docker**

If you use a docker container, the location block needs to be altered, to look something like this:

```nginx
location ~ /auth-(.*) {
        internal;
        proxy_pass http://[docker/hostIP]:[port]/api/?v1/auth&group=$1;
        proxy_set_header Content-Length "";
}
```
* Note: If you are using a reverse proxy, this should be added on the reverse proxy layer

### Subdomain

For subdomains, you need to call back to the domain organizr is on, this can be done differently depending on your installation method.

Native, with local DNS setup (This can also apply for containers): `http://web.home.lab/api/?v1/auth&group=$1`

Docker, using ip and port (This is assuming the container is running in bridge): `http://192.168.9.5:8080/api/?v1/auth&group=$1`

```nginx
location ~ ^/auth-(.*) {
    ## Has to be local ip or local DNS name
    proxy_pass https://web.home.lab/api/?v1/auth&group=$1;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    
}
```

## How to include the authorization block in a reverse proxy
All you need to do is include one line per reverse proxy block as the very first line:
`auth_request /auth-0;` Where **/auth-0** is the access level for admin.

Here is a sample of a reverse proxy with admin access:
```nginx
        location /[SERVICE] {
                auth_request /auth-0;
                proxy_pass http://[IP]:[PORT];
                add_header X-Frame-Options "SAMEORIGIN";
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
```
### Excluding a location from authentication
Most of our [examples](https://github.com/organizrTools/Config-Collections-for-Nginx/blob/master/Apps/sonarr.conf) already has this, but here is an explanation, using one of our examples(with headers removed).
```nginx
location /sonarr {
    proxy_pass http://127.0.0.1:8989/sonarr;
    auth_request /auth-0;
    location /sonarr/api { # We know that sonarr's api-endpoint is /api, so we are gonna open that up.
        auth_request off; # The line that actually opens it up
        proxy_pass http://127.0.0.1:8989/sonarr/api; # We need to tell nginx where to send the request
        }
}
```

***
## Custom Error Pages  

`error_page 400 401 402 403 404 405 408 500 502 503 504  $scheme://$server_name/?error=$status;`

With redirect

`error_page 401 $scheme://$server_name/?error=$status&return=$request_uri;`

`error_page 400 402 403 404 405 408 500 502 503 504  $scheme://$server_name/?error=$status;`

##### Docker
You need to add this in your config to make error pages work. Dont recommended to make it domain-wide, adding it for certain locations (such as sonarr, radarr) does the trick.
```
proxy_intercept_errors on;
```

# Caddy

Using Caddy and reauth you can accomplish the same using the following block:
```nginx
  reauth {
    path /sonarr   # location that requires reauth
    # path /glances   # other directories can be listed
    #
    # if someone is not authorized for a page, send them here instead
    failure redirect target=https://<your_domain>/

    upstream url=https://<your_domain>/api/?v1/auth&group=<group_id>,cookies=true
  }
```

# Traefik

You can use Traefik's auth-forward feature to do the same.

Example docker-compose.yml block for Organizr:
```yaml
services:
  organizr:
    image: organizrtools/organizr-v2
    environment:
      - TZ
      - PUID=${USER_UID}
      - PGID=${USER_GID}
    labels:
      - "traefik.enable=true"
      - "traefik.organizr.frontend.rule=Host: www.your_domain.com"
      - "traefik.organizr.port=80"
    depends_on:
      - traefik
```

Example service that depends on user being authenticated to Organizr:
```yaml
services:
  nzbget:
    image: linuxserver/nzbget
    environment:
      - TZ
      - PUID=${USER_UID}
      - PGID=${USER_GID}
    labels:
      - "traefik.enable=true"
      - "traefik.frontend.rule=Host: nzbget.your_domain.com"
      - "traefik.frontend.auth.forward.address=http://organizr/api/?v1/auth&group=1"
      - "traefik.port=6789"
    depends_on:
      - traefik
      - organizr
```