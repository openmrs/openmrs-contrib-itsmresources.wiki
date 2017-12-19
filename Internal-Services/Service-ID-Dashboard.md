# Location
  - Production: bagaroi/Jetstream

# License
No license.

# Description of the service
ID Dashboard allows user creation.  It allows SSO for talk and atlas (atlas is not working, helpdesk we stopped using it). 

It keeps a copy of users in OpenLDAP and MongoDB. When modifying a user via formage, it will update both MongoDB and OpenLDAP. 

<https://wiki.openmrs.org/x/6YCtBQ>
<https://wiki.openmrs.org/x/9oXKB>

# How to access it
  - <https://id.openmrs.org>
  - <https://id.openmrs.org/panel/> -> Formage


# How to restart it

```
docker-compose restart web
```

# Make logging more verbose
Add `LOG_LEVEL=trace` to the docker environment variables. Omitting this will force it to only at the `info` level.

# Logs location
- `/opt/id/data/logs/openmrsid.log`
