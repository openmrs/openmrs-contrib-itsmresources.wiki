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

# Backups and restores

#### Backup
    - Stop your OpenLDAP server
    - Make a copy of LDAP config directory (/etc/ldap/slapd.d) and LDAP data directory (/var/lib/ldap) to your backup directory as a tarball
    - Start OpenLDAP server

#### Restore
    - Stop your OpenLDAP server
    - Replace the contents of LDAP config directory and LDAP data directory with the contents extracted
    - Start OpenLDAP server


* Using slapcat/slapadd is not recommended and can lead to inconsistencies. 

# Logs
``` shell
cd /root/docker/ldap
docker-compose logs -f
```