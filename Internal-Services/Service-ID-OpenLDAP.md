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
    - Stop your OpenLDAP server (`docker-compose stop ldap`)
    - Make a copy of LDAP config directory (`/etc/ldap/slapd.d` from inside docker, `/data/docker/volumes/ldap_config` from the host) and LDAP data directory (`/var/lib/ldap` from inside docker, `/data/docker/volumes/ldap_database` from the host) to your backup directory as a tarball
    - Start OpenLDAP server (`docker-compose start ldap`)

#### Restore
    - Stop your OpenLDAP server (`docker-compose stop ldap`)
    - Replace the contents of LDAP config directory (`/etc/ldap/slapd.d` from inside docker, `/data/docker/volumes/ldap_config` from the host) and LDAP data directory (`/var/lib/ldap` from inside docker, `/data/docker/volumes/ldap_database` from the host) with the contents extracted
    - Start OpenLDAP server (`docker-compose start ldap`)

* Using slapcat/slapadd is not recommended and can lead to inconsistencies. 

# Logs
``` shell
cd /root/docker/ldap
docker-compose logs -f
```


# Troubleshooting

## LDAP refusing to start
If the docker container is refusing to start, a easy solution can be:
  - copy the data from the old volumes (check backup procedure)
  - destroy containers and volumes (`docker-compose down -v`)
  - start docker containers (`docker-compose up -d`)
  - apply the restore procedure

