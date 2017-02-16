# Location
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE


# License
No license.

# Description of the service
Link shortener (yourls software)
OpenMRS uses om.rs for short links. These are handled by [YOURLS](https://yourls.org/), a PHP app for URL shortening.
Data is stored in mysql. 

This is a replacement for <http://go.openmrs.org> google shortener.

# How to access it
  - <http://om.rs/admin/>
  - <http://redirect.openmrs.org>

# How to restart it
`sudo service apache2 restart`

_Note: Apache is shared with multiple applications on the same box. Check the [Server Inventory](Server Inventory)_

# Logs location
_/var/log/apache2_

# Configuration files
_/etc/apache2/sites-available_

# Backups

Other than the Apache settings for the om.rs domain, YOURLS exists in two locations on the server:

| Type  | Location                         |
| ----- | -------------------------------- |
| Files | _/opt/www/redirect.openmrs.org/_ |
| Data  | MySQL `yourls` database          |

## Manual backup

Follow [[this recipe|Backups Strategy#how-to-upload-manual-backups]] to generate access keys and for tips on using `aws` cli client. Obviously, replace `YYYY-MM-DD` with today's date.

```bash
$ cd /opt/www
$ sudo tar czf redirect.openmrs.org-YYYY-MM-DD.tgz redirect.openmrs.org
$ sudo aws s3 cp redirect.openmrs.org-YYYY-MM-DD.tgz s3://openmrs-manual-backup/YOURLS/
$ sudo rm redirect.openmrs.org-YYYY-MM-DD.tgz
# Note MySQL credentials in /opt/www/redirect.openmrs.org/user/config.php
$ sudo mysqldump --user yourls_user yourls -p | gzip > yourls-YYYY-MM-DD.sql.gz
$ sudo aws s3 cp yourls-YYYY-MM-DD.sql.gz s3://openmrs-manual-backup/YOURLS/
$ sudo rm yourls-YYYY-MM-DD.sql.gz
```