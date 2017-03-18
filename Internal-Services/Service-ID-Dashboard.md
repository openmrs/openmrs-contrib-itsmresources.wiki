# Location
  - Staging: djoum/XSEDE
  - Production: batouri/XSEDE

# License
No license.

# Description of the service
ID Dashboard is the glue that holds the community together.
Currently we have to straddle two systems if users have issues registering, Atlassian Crowd (OpenLDAP) and Formage (MongoDB). We aim with this project to eliminate both and combine the solutions so we can see at a glance when users are in MongoDB, OpenLDAP or in both.

<https://wiki.openmrs.org/x/6YCtBQ>

<https://wiki.openmrs.org/x/9oXKB>

# How to access it
  - <https://id.openmrs.org>
  - <https://id-stg.openmrs.org>

  - <https://id.openmrs.org/panel/> -> Formage


# How to restart it
```
sudo su - node # login shell
cd /opt/id/
pkill -TERM node # kill node if it's running (gracefully)
./start.sh
tail -f nohup.out # if things don’t seem to work or you want to verify it restarted. Give it about 30s to a minute and it should be up.
exit
```

Or:

```
sudo su - node
/opt/id/stop.sh
/opt/id/start.sh
```


#### v 2.1.0 (not yet deployed) 
```
sudo docker-compose -f /opt/id/docker-compose-prod.yml restart web
sudo docker-compose -f /opt/id/docker-compose-prod.yml logs -f web
```
**IMPORTANT**: ALWAYS use the above compose file as it is secured for production.

Other services include: `mongodb` and `openldap`.

# Make logging more verbose

Open up `/opt/id/docker-compose-prod.yml` and under the `environment` key, directly below the `NODE_ENV` entry, 
add `LOG_LEVEL=trace`, omitting this will force it to only at the `info` level.

**NB**: This is already done in production, to remove it, simply delete the `LOG_LEVEL` entry.  

# Logs location
- `/opt/id/data/logs/openmrsid.log`
