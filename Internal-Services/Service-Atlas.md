# Location
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# License
No license (in-house).

# Description of the service
Displays locations of Openmrs-related servers.
In-house made product, check <https://github.com/search?q=org%3Aopenmrs+atlas>

Setup and installation is on the README file. 
Relies on phantomjs (and cron task) to work. 

# How to access it
  - <https://atlas.openmrs.org>
  - <https://atlas-stg.openmrs.org>

# How to restart it
`sudo service apache2 restart`

_Note: Apache is shared with other applications on the same box. Check the [Server Inventory](Server Inventory)_

# Logs location
? _/var/log/apache2_
