# Installing Docker systems

## Docker Container Images

Its best if you are already a bit familiar with Docker, have it installed, etc.
And, they have Organizr available in three flavors:
[DockerHub](https://hub.docker.com/r/organizrtools/organizr-v2/)

Currently in these variants:
* x86-64 aka Desktop
* ARMHF

### Example Installation

```
docker create \
  --name=organizr \
  -v <path to data>:/config \
  -e PGID=<gid> -e PUID=<uid>  \
  -p 80:80 \
  organizrtools/organizr-v2
```

# Installing on NAS Devices
## Synology

### Step 1: Installing and configure Nginx


1. Install package "Web Station" for DSM

2. Open WebStation, choose "Generals settings" Tab, in Primary Http server choose "Nginx"


### Step 2: Configure PHP


1. In "General settings" Tab choose PHP with PHP 7.0 version.

2. In "PHP settings" Tab activate the cache for PHP 7.0 

3. Activate extension for: Openssl, pdo_sqlite, sqlite3, zip


### Step 3: Installing Organizr


1. Download the last version of Organizr on github

2. Download the latest version in the folder you had create for the "web station" package (web)

3. Give a name to your new folder in web like "Organizr" and change the owner in properties for "http".


### Step 4: Create vhost


1. In the "web station" package on dsm choose the "Virtualhost" Tab.

2. Create a new one and choose "name or port" for him.

3. Give him a root directory like (web/organizr)

4. Choose Nginx and PHP 7.0 for the Primary HTTP server and for PHP field.

### Access "Organizr"

Now you can access to Organizr with the ip adress of your Synology and the port you defined before. (ex: "http://192.168.1.15:5178")
***