# Location
  - Production: ako/Jetstream

# License
No license.

# Description of the service

LDAP. To be accessed by the ID Dashboard and Crowd. 

# How to access it

OpenLDAP is dockerized. It listens on 127.0.0.1:689. It's only accessible from ambam and baragoi machines. 

# How to restart it

``` shell
cd /root/docker/ldap
docker-compose restart ldap
```

# How to setup
Via ansible/docker compose apps. 


# Logs
``` shell
cd /root/docker/ldap
docker-compose logs -f
```