# Installing "Web server" and configure PHP

## Step 1: Installing and configure Nginx


1. Install package "Web Station" for DSM

2. Open WebStation, choose "Generals settings" Tab, in Primary Http server choose "Nginx"


## Step 2: Configure PHP


1. In "General settings" Tab choose PHP with PHP 7.0 version.

2. In "PHP settings" Tab activate the cache for PHP 7.0 

3. Activate extension for: Openssl, pdo_sqlite, sqlite3, zip



# Installing "Organizr" and configure access

## Step 3: Installing Organizr


1. Download the last version of Organizr on github

2. Download the latest version in the folder you had create for the "web station" package (web)

3. Give a name to your new folder in web like "Organizr" and change the owner in properties for "http".


## Step 4: Create vhost



1. In the "web station" package on dsm choose the "Virtualhost" Tab.

2. Create a new one and choose "name or port" for him.

3. Give him a root directory like (web/organizr)

4. Choose Nginx and PHP 7.0 for the Primary HTTP server and for PHP field.



***



# Access "Organizr"

Now you can access to Organizr with the ip adress of your Synology and the port you defined before. (ex: "http://192.168.1.15:5178")



***