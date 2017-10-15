# Hosts
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# License
No license.

# Description of the services

## Static resources
Static resources, including javadoc API documentation, are hosted at [resources.openmrs.org](http://resources.openmrs.org).
<http://docs.openmrs.org> is the same server.

- [The big removal](https://talk.openmrs.org/t/can-i-delete-these-files-from-resources/10245)
- [/tools/implementationid](https://talk.openmrs.org/t/error-while-connecting-to-the-implementation-server-to-verify-implementation/11169)
- [/eclipse](https://talk.openmrs.org/t/problems-installing-eclipse-plugins/10405)


# How to access it
  - <http://docs.openmrs.org>
  - <http://resources.openmrs.org>

# How to restart it
`sudo service apache2 restart`

_Note: Apache is shared with multiple applications on the same box. Check the [Server Inventory](Server Inventory)_

# Logs location
_/var/log/apache2_

# Configuration files
_/etc/apache2/sites-available_
