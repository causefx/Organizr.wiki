# Auto Installer - OWI

![menu](https://i.imgur.com/a6qWJ7P.png)

### How do I run it?

1. Clone/Download the repo and extract the zip file to your **Desktop**. [Link](https://github.com/elmerfdz/OrganizrInstaller)
2. Navigate to \OrganizrInstaller\windows\owi . 
3. Right-click on 'owi_installer.bat' and click on 'Run as administrator'
4. Installer will ask you for the nginx install location, type in the full path as per the e.g. c:\nginx

**Note**: 
1. Installer will ask you for the Nginx install location, type in the full path as per the e.g. **c:\nginx**

2. You can use any drive for your nginx install but the script requires that you install it on the root directory as per the above example.

3. The installer will ask you to provide the password of the current user during installation, the nginx service requires that you run it under a user account instead of the 'Local System' account, if you don't then you won't be able to save and reload your Nginx config.

### What does it do?
- Downloads Nginx, PHP, NSSM and Visual C++ Redistributable
- Creates services for Nginx and PHP
- Downloads Organizr
- Configures PHP as per Org requirements
- Adds in a working Nginx conf file with PHP block enabled

**Optional**

- Generate SSL certificates (Let's Encrypt) for your domain.

### Requirements
- Latest version of PowerShell, if you're on Windows 7/Win Server 2008 [download](https://www.microsoft.com/en-us/download/details.aspx?id=54616)
- Windows 10 recommended over Windows 7 but it should work on Windows 7 if you have the latest version of PowerShell.
- The user account running the installer should have admin privileges. 
- The user account running the installer must have a password set.

### Tested on?
- Windows 10 Pro (Fall creators update)
- Windows Server 2012 R2

### OS Architecture
- Currently x64 bit OS only.

# Manual Install: Installing Nginx & Running it as a Service

***Note 1:** There is an issue running NSSM created services on the Windows 10 Creator's Update, after you've created the services run the following command for each service `nssm set ServiceName AppNoConsole 1`  in cmd (run as admin)

***Note 2:** For the above to work, you would also need to grab the latest pre-release build from https://nssm.cc/builds
## Step 1: Installing Nginx



1. Download Nginx from: http://nginx.org/en/download.html
2. Install Nginx to your preferred location
3. Copy the Nginx folder to your preferred location e.g. c:\
4. If you want to run Nginx as a service then go the 'Running Nginx as a service' section, if not continue.
5. Go to the location you copied the Nginx folder e.g. c:\nginx
6. Double click on 'nginx.exe' in c:\nginx , nginx should now be running on your system
7. To verify, open a browser and type localhost and press enter. If you get "Welcome to nginx!” message then Nginx has been installed successfully. <br> 
**Note:** you would need to open 'nginx.exe' every time you reboot your system, to avoid this, install Nginx as a service.

## Step 2: Running Nginx as a service
1. Download NSSM from: https://nssm.cc/download
2. Copy the nssm.exe from the win32 or win64 folder depending on your system to C:\Windows\System32
3. Open cmd as admin, navigate to C:\Windows\System32
4. Type in this command without the quotes “nssm install nginx”
5. Path = C:\nginx\nginx.exe
6. Startup directory = C:\nginx

<a href="http://imgur.com/h21f0uB"><img src="http://i.imgur.com/h21f0uB.png" title="source: imgur.com" /></a>

7. Install service
8. Make sure you run the service as the admin account
 * Open run and type in services.msc
 * Search for the nginx service we just installed
 * Double-click and go to the Log On tab
 * Select ‘This account:’ and fill in your account details and then press ok.
 * Right click on the nginx service and restart
	
9. Making your Nginx install PHP ready, uncomment the following code from your nginx.conf file (c:\nginx\conf\nginx.conf)

```
        location ~ \.php$ {
            fastcgi_pass   127.0.0.1:9000;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }
```

10. To verify, open a browser and type localhost and press enter. If you get "Welcome to nginx!” message then Nginx has been installed successfully.

# Installing PHP & Running as a service on Windows
***Note 1:** There is an issue running NSSM created services on the Windows 10 Creator's Update, after you've created the services run the following command for each service `nssm set ServiceName AppNoConsole 1`  in cmd (run as admin)

***Note 2:** For the above to work, you would also need to grab the latest pre-release build from https://nssm.cc/builds

## Installing PHP for Windows

1. Download PHP for Windows from here: http://windows.php.net/download (Non Thread Safe version used in this guide)
2. Create a folder called PHP under your Nginx directory e.g. C:\nginx\php and copy the downloaded files to this folder

## Running PHP as a service
Install NSSM by following steps 1 & 2 from [here.](https://github.com/causefx/Organizr/wiki/Windows-Installation:--Nginx-%7C-PHP-%7C-Organizr#step-2-running-nginx-as-a-service)
1. If you’ve got ‘nssm’ already setup, open command prompt as admin. 
2. Type in the following cmd without the quotes “nssm install php”
3. Path = C:\nginx\php\php-cgi.exe
4. Startup directory = C:\nginx\php
5. Arguments =     -b 127.0.0.1:9000
6. Install Service

<a href="http://imgur.com/KTKCbDs"><img src="http://i.imgur.com/KTKCbDs.png" title="source: imgur.com" /></a>

7. On the opened cmd prompt type in “nssm start php” (without the quotes) to start the PHP service.
8. If the installed PHP service doesn’t start, then try manually running the ‘php-cgi.exe’ file in C:\nginx\php\  , If you get a missing ‘VCRUNTIME’ related error then follow the solution on this link: http://stackoverflow.com/questions/30811668/php-7-missing-vcruntime140-dll
9. Make a copy  of one of the php.ini-development or php.ini-production files and rename it to php.ini
10. Open the php.ini file and search for the following and uncomment each:
* extension_dir = "ext"
* extension=php_openssl.dll
* extension=php_pdo_sqlite.dll
* extension=php_curl.dll
* extension=php_sqlite3.dll

Please note that if you are running PHP 7.2 or higher, look for the below lines and uncomment them instead:
* extension_dir = "ext"
* extension=openssl
* extension=pdo_sqlite
* extension=curl
* extension=sqlite3

Also, uncomment the following line and add "ext" to the end of it:
* sqlite3.extension_dir =

So that is becomes: "sqlite3.extension_dir = ext" (without the quotes)

11. On the opened cmd prompt type in “nssm restart php” (without the quotes) to restart the PHP service to apply the changes in php.ini.


**Note:** Organizr requires php_pdo_sqlite.dll & php_openssl.dll extensions

# Installing Organizr

1. Make sure you have setup Niginx and PHP
2. Make sure you have enabled php_pdo_sqlite.dll & php_openssl.dll PHP extensions.
3. [Download](https://github.com/causefx/Organizr/releases) the latest release of Organizr.
4. Open the downloaded organizr zip file and copy all files and paste them in the web root folder c:\nginx\html\ 
* OR If you prefer you can create sub-directory called organizr under c:\nginx\html and paste the copied organizr files in that folder. 
5. Goto http(s)://localhost/index.php

# Sample Config Files

**Nginx.conf**

You can copy the following if you wish and replace the content in your nginx.conf file

```


#user  nobody;
worker_processes  1;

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
        #CHANGE THESE LINES##########
        server_name  dev.organizr.us localhost;
        root   html/Organizr;
        #############################
        index  index.php index.html index.htm;
        error_page 400 401 403 404 405 408 500 502 503 504  /error.php?error=$status;
        location / { }
        location ~ \.php$ {
            fastcgi_pass   127.0.0.1:9000;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }

    }

}


```