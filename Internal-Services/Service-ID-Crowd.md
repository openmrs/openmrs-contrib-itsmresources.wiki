# Location
  - Staging:
  - Production: batouri/XSEDE

# License
Free license renewed every year.

# Description of the service
Interface between OpenLDAP and Atlassian products.

# How to access it
<https://id.openmrs.org/crowd/>

# How to restart it
```
sudo su -
service crowd restart
exit
```

# How to setup new box
dump db on old box
scp over /opt/crowd* and dbdump
chown -R crowd:crowd /opt/crowd*
set home dir in /opt/crowd/crowd-webapps
create db and import

# Logs location
_/opt/crowd/apache-tomcat/logs/_