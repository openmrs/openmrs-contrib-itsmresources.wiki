# Hosts
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# License
No license.

# Description of the service
Offers http level redirections and static resources.
SCRAP tool for automatic errors is available there too, from <https://github.com/openmrs/openmrs-contrib-scrap>

# How to access it
  - <http://redirect.openmrs.org>
  - <http://errors.openmrs.org>
  - <http://resources.openmrs.org>

# How to restart it
`sudo service apache2 restart`

_Note: Apache is shared with other applications on the same box. Check the [Server Inventory](Server Inventory)_

# Logs location
_/var/log/apache2_

# Configuration files
_/etc/apache2/sites-available_
