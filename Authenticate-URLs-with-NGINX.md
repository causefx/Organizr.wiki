This guide assumes that you have Organizr already running under NGINX.

Suppose you have a location block in NGINX that you only wish to make available to logged in Organizr users or administrators. You can use NGINX's auth_request feature with Organizr. Each time NGINX is asked to serve a protected URL, it checks with Organizr to see if it's ok before proceeding.

In your main server block, insert the following:

    location = /auth_request {
        internal;
        rewrite ^ /auth.php?user;
    }

Then, in any location block where you would like NGINX to ask Organizr if the user is logged in:

    location ^~ /protected/ {
        auth_request /auth_request;
        proxy_pass ...
    }

Or maybe you want to make something available to your local network without authentication, but not to the outside world:

    location ^~ /protected/ {
        auth_request /auth_request;
        allow 192.168.0.0/24;
        satisfy any;
        proxy_pass ...
    }        

You can also have NGINX redirect to the login page if authentication fails. In the main server block:

    error_page 401 = @error401;
    location @error401 {
        return 302 /;
    }

See https://github.com/causefx/Organizr/issues/141#issuecomment-286975091 for additional options and features, including admin-only access and blocking specific users.