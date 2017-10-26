# Installing on Linux

## GIT
1. `cd` to the parent directory of where you want to place Organizr.
2. Run `sudo git clone https://github.com/causefx/Organizr`
3. Run `sudo chown -R www-data:www-data /path/to/Organizr`
4. Open your Web Browser to the location where you placed the file i.e. `http://localhost/Organizr`

## ZIP Download
1. Run `sudo wget https://github.com/causefx/Organizr/archive/master.zip`
2. Run `sudo unzip master.zip -d /path/to/web/`
3. Run `sudo chown -R www-data:www-data /path/to/Organizr`
4. Open your Web Browser to the location where you placed the file i.e. `http://localhost/Organizr`

## Install Optional Components
1. Run `sudo apt-get install php7.0-zip`
2. Run `sudo apt-get install php7.0-xml`

Verify that everything is green by going to domain.com/check.php