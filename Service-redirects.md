# Hosts
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# License
No license.

# Description of the services
Link shortener. 

# How to access it
  - <http://om.rs>
  - <http://redirects.openmrs.org>

# How to restart it
`sudo service apache2 restart`

_Note: Apache is shared with multiple applications on the same box. Check the [Server Inventory](Server Inventory)_

# Logs location
_/var/log/apache2_

# Configuration files
_/etc/apache2/sites-available_
