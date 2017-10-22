# Plex SSO

**Note:** Plex SSO doesn't work on a subdomain i.e. plex.domain.com, you would need to setup Plex as a sub-directory on Nginx i.e. domain.com/plex. To do that, use the following Nginx config for plex, don't tweak anything:

## **Part 1: Nginx setup**

```
        location /plex/ {
            proxy_pass http://plex-upstream/;
            include config/proxy.conf;
        }
        if ($http_referer ~* /plex/) {
            rewrite ^/web/(.*) /plex/web/$1? redirect;
        }  
```
Contents of the above included proxy.conf file
```
client_max_body_size 10m;
client_body_buffer_size 128k;
proxy_bind $server_addr;
proxy_buffers 32 4k;
#Timeout if the real server is dead
proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;
# Advanced Proxy Config
send_timeout 5m;
proxy_read_timeout 240;
proxy_send_timeout 240;
proxy_connect_timeout 240;
proxy_hide_header X-Frame-Options;
# Basic Proxy Config
proxy_set_header Host $host:$server_port;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto https;
proxy_redirect  http://  $scheme://;
proxy_http_version 1.1;
proxy_set_header Connection "";
proxy_no_cache $cookie_session;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```
After you've added the above, go to domain.com/plex and see if Plex loads up for you, if it does, you've completed part 1 successfully.

## Part 2: Organizr setup

There are 2 ways to do this, if the 1st method doesn't work for you, try the other.

### 1. Using full URL for the Plex tab

**a) Edit tabs page [Settings > Edit Tabs]**

![](https://i.imgur.com/q311L2U.png)

Tab Name = Plex

Tab URL  = https://domain.com/plex

**b) Plex Homepage Settings [Settings > Edit Homepage > Plex]**

![](https://i.imgur.com/jsQJMo7.png)

Plex URL      = http://YourLocalPlexIP:32400

Plex Token    = Click on 'GET PLEX TOKEN'

Plex Tab Name = plex

Plex Tab URL  = https://domain.com/plex

