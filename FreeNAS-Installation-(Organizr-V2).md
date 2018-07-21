### 1. Preparing the Jail
We need to get a jail up and running that can host Organizr. In the current version of FreeNAS (11.1), the best method of accomplishing this is through using iocage CLI. In future versions of FreeNAS, this step shouldn't change, as long as FreeNAS still uses iocage.
```
iocage create --basejail --release=11.1-RELEASE --name=Organizr bpf=yes vnet=on dhcp=on boot=on
```
Afterwards, we must enter the jail to install the required packages and allow them to run at boot.
```
iocage exec Organizr
pkg install -y nano nginx git php72 php72-curl php72-pdo php72-sqlite3 php72-simplexml php72-zip php72-openssl curl php72-hash php72-json php72-session php72-pdo_sqlite php72-filter
sysrc nginx_enable=YES
sysrc php_fpm_enable=YES
cd /usr/local/www
git clone -b v2-develop https://github.com/causefx/Organizr
chown -R www:www /usr/local/www/
```

### 2. Setup PHP
Edit php-fpm.conf and php.ini to enable the required settings.
```
echo 'listen = /var/run/php-fpm.sock' >> /usr/local/etc/php-fpm.conf
echo 'listen.owner = www' >> /usr/local/etc/php-fpm.conf
echo 'listen.group = www' >> /usr/local/etc/php-fpm.conf
echo 'listen.mode = 0660' >> /usr/local/etc/php-fpm.conf
cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini
sed -i -e 's/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' /usr/local/etc/php.ini
sed -i -e 's/;date.timezone =/date.timezone = "Universal"/g' /usr/local/etc/php.ini
```

### 3. Setup Nginx
Delete Nginx's original generic configuration file and replace it. This new config file found below has the bare minimum required to allow Organizr to run.
```
rm /usr/local/etc/nginx/nginx.conf
nano /usr/local/etc/nginx/nginx.conf
```
Paste in the following:
```
user  www;
worker_processes  auto;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       80;
        server_name  localhost;

        root   /usr/local/www/Organizr;
       
        location / {
            index  index.php index.html index.htm;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /usr/local/www/nginx-dist;
        }
     
        location ~ \.php$ {
            fastcgi_split_path_info ^(.+\.php)(/.+)$;
            fastcgi_pass unix:/var/run/php-fpm.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $request_filename;
            include fastcgi_params;
        }
    }
}
```

### 4. Completion
Start the required services.
```
service php-fpm start
service nginx start
```
Type `ifconfig` to determine your IP address, then type that IP address into a browser to begin the setup wizard for Organizr V2. Congratulations! 