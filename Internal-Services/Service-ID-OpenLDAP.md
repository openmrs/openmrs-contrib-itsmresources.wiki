# Location
  - Staging:
  - Production:

# Description of the service

# How to access it

# How to restart it

# How to setup
sudo slapcat -v -l ~/ldapbackup.ldif -f /etc/ldap/slapd.conf
cat ~/ldapbackup.ldif | egrep -v  "^(structuralObjectClass|entryUUID|creatorsName|modifiersName|createTimestamp|modifyTimestamp|entryCSN):" > ldapbackup-clean.ldif

Copy over clean ldif and slapd.conf to new server

stop slapd
copy slapd.conf to /etc/ldap/slapd.conf
slapadd -f /etc/ldap/slapd.conf -l ~/ldapbackup-clean.ldif
start slapd

# Logs location
