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

Check [Backups-Strategy](Backups-Strategy) to understand how to download or upload backups files from/to AWS S3.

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
We know that we cannot restart our LDAP containers. 
<https://issues.openmrs.org/browse/ITSM-4134>

If the docker container is refusing to start, a easy solution can be:
  - copy the data from the old volumes (check backup procedure)
  - destroy containers and volumes (`docker-compose down -v`)
  - start docker containers (`docker-compose up -d`)
  - apply the restore procedure

## Certificate expired

If you restart crowd and there's a certificate problem when attempting to login, the ldap might be using an old certificate. 
To verify the certificate, you can use:

```echo -n | openssl s_client -showcerts -connect ldap.openmrs.org:636 2>/dev/null | sed -n -e '/BEGIN\ CERTIFICATE/,/END\ CERTIFICATE/ p' | openssl x509 -text```

The expire date will be on the output. 

If the certificate is expired:
  - SSH to ldap.openmrs.org
  - go to `/etc/letsencrypt/archive/ako.openmrs.org` and update all the links (files with a `1`) to the new version: 
```
VERSION=5
ln -fs chain${VERSION}.pem chain1.pem
ln -fs privkey${VERSION}.pem privkey1.pem
ln -fs chain${VERSION}.pem chain1.pem
ln -fs cert${VERSION}.pem cert1.pem

ls -l
```
  - reboot the machine

That's caused by our inability to reconfigure the ldap certificates after we already initialised the database. 

## Find user groups

If you want to check if a user belongs to a group in LDAP, there's a bunch of way:
  - Check formage as mongodb has a copy of users created since January/2019 
  - Crowd. It might timeout.
  - JIRA or Wiki user management screen (if they've already logged in, as the groups are only loaded on those occasions)
  - Straight in LDAP


```
ssh ldap.openmrs.org
sudo -i
docker exec -it ldap_ldap_1 bash
SEARCH_USER=<username>
ldapsearch -LLL -D "cn=admin,dc=openmrs,dc=org" -W -b "cn=jira-users,ou=groups,dc=openmrs,dc=org" | fgrep $SEARCH_USER
ldapsearch -LLL -D "cn=admin,dc=openmrs,dc=org" -W -b "cn=jira-trunk-developer,ou=groups,dc=openmrs,dc=org" | fgrep $SEARCH_USER
ldapsearch -LLL -D "cn=admin,dc=openmrs,dc=org" -W -b "cn=confluence-users,ou=groups,dc=openmrs,dc=org" | fgrep $SEARCH_USER
# creds in LP

```

## Rename user
Check [Rename user](Rename-user) docs. 