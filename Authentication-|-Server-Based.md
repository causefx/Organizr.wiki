# NGINX
This guide assumes that you have Organizr already running under NGINX.

Server Authentication will allow you to secure any/all location blocks, only allowing authenticated Organizr users or administrators access.
## How to create an authorization block
Place a new location block under your server config like this:

**Admin**
```
location /auth-admin {
                internal;
                proxy_pass https://[my domain]/auth.php?admin;
                proxy_pass_request_body off;
                proxy_set_header Content-Length "";
                proxy_set_header X-Original-URI $request_uri;
}
```
**User**
```
location /auth-user{
                internal;
                proxy_pass https://[my domain]/auth.php?user;
                proxy_pass_request_body off;
                proxy_set_header Content-Length "";
                proxy_set_header X-Original-URI $request_uri;
}
```

**Location Block Name [location /auth-admin]** - This can be anything you want.  Define to something that makes sense for you.  We will be calling this later in our reverse proxy blocks.

**rewrite code** - The line always has to start with this: `rewrite ^ /auth.php?` after that you can then add either:
* **admin** - Only allows Admins to access the block/page.
* **user** - Only allows logged in users to access the block/page.

After that you also have another optional argument you can add which is `ban`, this option allows you to not allow access to certain users.  Make sure to separate each username with a comma and do not include any spaces.  It also must be prefixed by a `&` symbol.


You may create as many authorization blocks as you need, one for admins only, i.e. auth-admin.  Only for any logged in users... etc...

**Docker**

If you use a docker container, the location block needs look like this:
 ```
location /auth-admin {
internal;
proxy_pass http://[dockerIP]:[port]/auth.php?admin;
proxy_set_header Content-Length "";
}
```

***

## How to include the authorization block in a reverse proxy
All you need to do is include one line per reverse proxy block as the very first line:
`auth_request /auth-admin;` Where **/auth-admin** is the name of the authorization block you made.

Here is a sample of a reverse proxy with admin access only:
```
        location /[SERVICE] {
                auth_request /auth-admin;
                proxy_pass http://[IP]:[PORT];
                add_header X-Frame-Options "SAMEORIGIN";
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
```
Here is a sample of a reverse proxy with user access:
```
        location /[SERVICE] {
                auth_request /auth-user;
                proxy_pass http://[IP]:[PORT];
                add_header X-Frame-Options "SAMEORIGIN";
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
```

***
## Custom Error Pages
Set anywhere in your NGINX config:  

`error_page 400 401 402 403 404 /error.php?error=$status;`

***
## Block Access to .JSON Files
Just include this block line anywhere in your NGINX config:
```
 location ~ (\.json$) {
    return 404;
}
```
***
## Block Access to Multiple Extensions
Just include this block line anywhere in your NGINX config:
```
location ~\.(json|db|log|)$ {
    return 404;
}
```