# Location
  - Staging:
  - Production:

# License
No license.

# Description of the service

# How to access it

# How to restart it

# How to setup

## New VM
```
* Install docs: https://github.com/openmrs/openmrs-contrib-id/blob/master/installing-openmrsid.md
* Git
  * sudo apt-get install git
* Node -- v0.8.x tree required, ubuntu 12.04 doesn’t package latest version
  * sudo apt-add-repository ppa:chris-lea/node.js-legacy
  * sudo apt-get update
  * sudo apt-get install nodejs=0.8.26-1chl1~precise1
* Additional LDAP instructions to configure LDAPS (TLS encryption):
  * copy cert from apache’s config and change ownership to openldap:openldap
    * sudo cp -r /etc/apache/ssl.* /etc/ldap
    * sudo chown -R openldap:openldap /etc/ldap/ssl.*
  * add certificates to slapd.conf:
    * TLSCACertificateFile    /etc/ldap/ssl.chain/gd_bundle.crt
    * TLSCertificateFile      /etc/ldap/ssl.crt/openmrs.org-cert.pem
    * TLSCertificateKeyFile   /etc/ldap/ssl.key/openmrs.org-key.pem
  * add ldaps:// uri to /etc/default/slapd
    * SLAPD_SERVICES="ldap:/// ldapi:/// ldaps:///"
  * restart slapd
    * sudo service slapd restart
  * open port 636
    * sudo ufw allow from <<OpenMRS ID IP>> to any port 636 proto tcp
```

## From backup
```
sudo slapcat -v -l ~/ldapbackup.ldif -f /etc/ldap/slapd.conf
cat ~/ldapbackup.ldif | egrep -v  "^(structuralObjectClass|entryUUID|creatorsName|modifiersName|createTimestamp|modifyTimestamp|entryCSN):" > ldapbackup-clean.ldif
```
Copy over clean ldif and slapd.conf to new server

```
stop slapd
copy slapd.conf to /etc/ldap/slapd.conf
slapadd -f /etc/ldap/slapd.conf -l ~/ldapbackup-clean.ldif
start slapd
```

# Logs location
