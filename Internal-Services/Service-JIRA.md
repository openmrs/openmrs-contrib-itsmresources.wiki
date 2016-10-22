# Location
  - Staging: djoum/XSEDE
  - Production: batouri/XSEDE

# Description of the service
Issue tracker.

# How to access it
  - <http://issues.openmrs.org/>
  - <http://issues-stg.openmrs.org/>

# How to restart it

`sudo service jira restart`

# Logs location
```
sudo su -
```
```
su - jira
```
```
tail -f /opt/jira/logs/catalina.out
```
```
tail -f /opt/jira-data/logs/atlassian*.log
```
?
