# Hosts
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# License
No license.

# Description of the services

## Static resources
Static resources, including javadoc API documentation, are hosted at [resources.openmrs.org](http://resources.openmrs.org).

## Redirects using [YOURLS](https://yourls.org/)
OpenMRS uses om.rs for short links. These are handled by [YOURLS](https://yourls.org/), a PHP app for URL shortening.

## Error reporting
A custom SCRAP tool is used for automatic error reporting from OpenMRS instances. Code is available at [openmrs/openmrs-contrib-scrap](https://github.com/openmrs/openmrs-contrib-scrap). OpenMRS implementations are configured with a Global Property `reportProblem.url` that points to this service &ndash; e.g., see [this page](http://demo.openmrs.org/openmrs/adminui/systemadmin/globalproperties/manageGlobalProperties.page#/list) on demo. 

# How to access it
  - <http://om.rs>
  - <http://redirect.openmrs.org>
  - <http://errors.openmrs.org>
  - <http://resources.openmrs.org>

# How to restart it
`sudo service apache2 restart`

_Note: Apache is shared with multiple applications on the same box. Check the [Server Inventory](Server Inventory)_

# Logs location
_/var/log/apache2_

# Configuration files
_/etc/apache2/sites-available_
