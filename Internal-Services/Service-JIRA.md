# Location
  - Staging: djoum/XSEDE
  - Production: batouri/XSEDE

# License
Free license renewed every year.

# Description of the service
Issue tracker. <https://wiki.openmrs.org/x/5wARAQ>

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

# Setup

* OS
  * adduser jira
  * passwd -l jira
  * sudo apt-get install postfix
* Java
  * sudo apt-get install openjdk-7-jre-headless
* Apache
  * sudo apt-get install apache2
  * Copy over SSL certs from old box to /etc/apache2/ssl.
  * set up site config in sites-available
    * sudo mkdir -p /opt/www/issues.openmrs.org
    * sudo  a2enmod proxy_ajp ssl headers rewrite proxy_http
* Mysql
  * sudo apt-get install mysql-server
  * run mysql_secure_installation
  * create database jiradb;
  * grant all privileges on jiradb.* to ‘jirauser’@’localhost’;
* UFW
  * sudo ufw allow 80, 443, 22/tcp
* Jira (need verbose commands)
  * Migrate from old box
    * sync /opt/jirahome and /opt/atlassian-jira to /opt on new box
      * rename atlassian-jira to jira
    * dump jiradb and sync to new box
    * convert mysqldump from myisam to innodb using sed (if needed)
      * sed -i.bak 's#MyISAM#innodb#g' jiradbdump.sql
    * import db mysql -u root -p < jiradump.sql
    * grant jirauser access to db
    * chown jira:jira /opt/jira*
    * if testing edit setenv.sh
      * uncomment notifications
    * edit opt/jira/bin/permgen.sh
    * change JAVA_HOME to /opt/jira/jre/
  * Upgrading Jira
    * set up 503 redirect
    * disable voters and watchers plugin
    * stop jira
    * dump database
    * copy jirahome directory
    * run installer
      * wait for upgrade to complete
    * make note of changed files
    * modify user.sh
      * add jira user
    * modify server.xml
      * port 8005->8049
      * port 8080->8040
      * uncomment ajp line port 8009->8041 redirect port 8443 -> 8444
    * chown -R jira:jira /opt/jira*
    * update modules



# Backup Jira using the GUI

Create a maintenance outage in status.io and announce the outage in talk.

```
sudo su -
```
```
su - jira
```
```
vim /opt/jira/conf/setenv.sh
change JVM_MINIMUM_MEMORY="4g"
change JVM_MAXIMUM_MEMORY="5g"
Jira needs at least this much JVM to successfully run the GUI xml backup.
```
```
vim /opt/confluence/conf/server.xml #and look for this line <Context path="" docBase="${catalina.home}/atlassian-jira" reloadable="false" useHttpOnly="true">
change path="" to path="/jira" #this will make sure nobody can access jira and only you can.
```
```
/opt/jira/bin/.stop-jira.sh
```
```
/opt/jira/bin/.start-jira.sh
```

After jira starts again, go to https://issues.openmrs.org/jira and log-in
go to Systems in the wrench on the right and log-in once again.
Look for backup on the left and click on it.
use filename "jira-backup-YYYY-MM-DD" and click backup.
you can tail the logs to see how it goes but, the GUI does not give you a status, so you will have to watch it until its done.
once its done you will need to change the JVM to the original values and change setenv.sh PATH="" and restart jira.
