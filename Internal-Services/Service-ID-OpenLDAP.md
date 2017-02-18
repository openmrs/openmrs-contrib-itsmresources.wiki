# Location
  - Staging: djoum/XSEDE
  - Production: batouri/XSEDE

# License
No license.

# Description of the service

Since OpenLDAP communicates with Atlassian Crowd and ID Dashboard, we do not expose it publicly.

# How to access it

OpenLDAP is now dockerized as part of ID Dashboard. It listens on 127.0.0.1:389 and does not use TLS as it's not publicly accessible.

# How to restart it

``` shell
sudo docker-compose -f /opt/id/docker-compose-prod.yml restart openldap

sudo docker-compose -f /opt/id/docker-compose-prod.yml logs -f openldap

```

# How to setup
``` shell
sudo docker-compose -f /opt/id/docker-compose-prod.yml up -d openldap
```

# Logs location
