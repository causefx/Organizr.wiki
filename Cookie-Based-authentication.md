# NGINX

This guide assumes that you have Organizr previously running under NGINX and you're using reverse proxy with your services. 

Reverse Proxy is a requirement. 

First, set your chosen cookie password in Organizr: 
<img src="https://cloud.githubusercontent.com/assets/10834935/23854004/43fa89e2-07e7-11e7-9b74-03c583924997.png"></img>

Then insert into each NGINX proxy block:

    location /plexpy {
        if ($cookie_cookiePassword != "TestPassword") { return 403; }
        add_header X-Frame-Options "SAMEORIGIN";
        proxy_pass http://127.0.0.1:8181;
    }

Once configured, ensure that you logout of Organizr and log back in.