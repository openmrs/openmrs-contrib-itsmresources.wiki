There's no easy way to rename a user from crowd or jira. The steps described below worked and history was preserved for talk and JIRA. 

We have to hack it straight to LDAP. Make sure to copy the output of these commands to the relevant JIRA ticket. It's recommended to do a backup before (check [LDAP docs](Service-ID-OpenLDAP) for details). 

## Step 0: Ensure user access

Make sure the user is in formage. Ask the user to login again or reset their password if that's not the case. 

Take printscreens of recent activity for JIRA, wiki and Talk for the user. 

Login to formage and retrieve their password hash. Save somewhere. 
Replace it with a password you know. 


## Step 1: modify LDAP
```
$ ssh ldap.openmrs.org
$ sudo -i
$ vi modify-user-<current username>.ldif
dn: uid=<current username>,ou=users,dc=openmrs,dc=org
changetype: modrdn
newrdn: uid=<new username>
deleteoldrdn: 1

$ docker cp modify-user-<current username>.ldif ldap_ldap_1:/root
$ docker exec -it ldap_ldap_1 bash

# list current data
$ USER="<current username>"
$ ldapsearch -LLL -D "cn=admin,dc=openmrs,dc=org" -W -b "uid=${USER},ou=users,dc=openmrs,dc=org"
# creds in LP 

$ ldapmodify -D "cn=admin,dc=openmrs,dc=org" -W -f /root/modify-user-<current username>.ldif
# creds in LP 

# list new data
$ USER="<new username>"
$ ldapsearch -LLL -D "cn=admin,dc=openmrs,dc=org" -W -b "uid=${USER},ou=users,dc=openmrs,dc=org" 
# creds in LP 
```


## Step 2: Rename in formage

Login to [formage](https://id.openmrs.org/panel/model/user) and edit the user to the new username. 


## Step 3: Verify access

Login to talk, ID, JIRA and Wiki with the new username. Check recent activity for talk, JIRA and wiki. 
In talk, disconnect all other active logins. 

## Step 4: Recover old password

In formage, edit the user password to the old hash. 

