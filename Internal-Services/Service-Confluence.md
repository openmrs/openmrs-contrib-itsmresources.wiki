# Location
  - Staging: douala/XSEDE
  - Production: bamenda/XSEDE

_Note: There are plans of moving it to Jetstream_

# Description of the service
Wiki pages.

# How to access it
  - <https://wiki.openmrs.org>
  - <https://wiki-stg.openmrs.org>

# How to restart it
sudo service confluence restart

# Logs location
```
sudo su -
```
```
su - confluence
```
```
tail -f /opt/confluence/logs/catalina.out
```
```
tail -f /opt/confluence-data/logs/atlassian*.log
```

# Upgrade guidelines
## Pre Start of Maintenance

* put up maintenance banner on wiki
* update add-ons
* download confluence release and chmod +x it
* change 503 message to maintenance message
* Disable pingdom alerts right before start of maintenance



## Start of Maintenance
* stop confluence
* sudo service confluence stop
* dump database for backup
* mysqldump -u root -p confluence > /tmp/conflunce_backup.sql
* Backup confluence-data
* cp -r /opt/confluence-data to opt/confluence.bak
* run installer
* sudo ./atlassian-confluence-*.bin
* don't backup home data
* take note of modified/added files
* it automatically starts on completion
* stop confluence when done upgrading
* tail logs to figure out when this happens
* tail -f /opt/confluence-data/logs/atlassian-confluence.log
* sudo serving confluence stop
* check setenv.sh JAVA_OPTS
* sudo vim /opt/confluence/bin/setenv.sh
* -XX:+UseParallelOldGC -Xms2048m -Xmx4096m -XX:MaxPermSize=1024m
* modify user.sh
* sudo vim /opt/confluence/bin/user.sh
* set user to confluence
* modify server.xml
* (+) <Connector port="8051" minSpareThreads="5" maxThreads="256" protocol="AJP/1.3" URIEncoding="UTF-8" />
* (Re)Set proper permissions
* sudo chown -R confluence:confluence /opt/confluence*
* Start confluence
* wait awhile
* Update add-ons
* Change back apache 503 to regular error message
* comment out maintenance lines in /etc/apache2/sites-available/wiki.openmrs.org
* sudo service apache2 reload
* Remove maintenance banner from space sidebar



Modified files:
*     confluence/WEB-INF/classes/seraph-config.xml
*     bin/catalina.sh
*     bin/setenv.sh
*     conf/server.xml
*     bin/user.sh
Removed files:
*     confluence/WEB-INF/lib/xwork-1.0.3.4.jar
*     confluence/WEB-INF/classes/crowd.properties
Added files:
*     confluence/WEB-INF/lib/xwork-1.0.3.6.jar
*     confluence/WEB-INF/classes/crowd.properties.orig
*     bin/config/ehcache.xml
