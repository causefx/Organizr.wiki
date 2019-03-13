## Backups
Important locations:
* `/Dashboard/config/api/config/config.php` (dashboard being the folder organizr is in)
* and the database folder

## Restore from Backup
1. Install Organizr as you would normally
2. Copy the above files into their correct location, overwriting the existing files.
2,5. If you placed the database-folder elsewhere, you need to update the `dbLocation` value in config.php
3. Restart the docker (or process if not in docker) and refresh the web page for Organizr