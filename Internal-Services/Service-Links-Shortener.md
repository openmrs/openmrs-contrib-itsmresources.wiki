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

# Manual backups
_s3://openmrs-manual-backup/YOURLS/redirect.openmrs.org-YYYY-MM-DD.tgz_