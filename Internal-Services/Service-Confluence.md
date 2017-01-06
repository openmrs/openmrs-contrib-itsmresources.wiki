# Location
  - Staging: douala/XSEDE
  - Production: bamenda/XSEDE

_Note: There are plans of moving it to Jetstream_

# License
Free license renewed every year.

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

# Setup

* OS
  * adduser confluence
  * passwd -d confluence
* apt-get install postfix
* Java
  * (download  jdk-7u15-linux-x64 )
  * tar -xvf /tmp/jdk-7u15-linux-x64.gz
  * mkdir /usr/lib/jvm
  * mv /tmp/jdk1.7.0_15/ /usr/lib/jvm/
  * sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk1.7.0/bin/java" 1
  * sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk1.7.0/bin/javac" 1
  * sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/lib/jvm/jdk1.7.0/bin/javaws" 1
* iptables
  * iptables -A INPUT -p tcp -d 149.165.228.68 --dport 8050 -j ACCEPT
  * (temporary transitory for external apache reverse proxy server in to new host)
  * iptables-save
* Apache
  * Copy SSL keys from old host
  * set up apache site config based on old host
* Confluence
  * cd /tmp
  * wget http://www.atlassian.com/software/confluence/downloads/binary/confluence-3.5.9-std.tar.gz
  * tar -xvf /tmp/confluence-3.5.9-std.tar.gz
  * mv /tmp/confluence-3.5.9-std /opt
  * chown -R confluence.confluence /opt/confluence-3.5.9-std
  * ln -s /opt/confluence-3.5.9-std/ /opt/confluence
  * chown -R confluence.confluence /opt/confluence
  * vi /opt/confluence/bin/setenv.sh
    * (-) JAVA_OPTS="-Xms256m -Xmx512m -XX:MaxPermSize=256m $JAVA_OPTS -Djava.awt.headless=true "
    * (+) JAVA_OPTS="-XX:+UseParallelOldGC -Xms1024m -Xmx1024m -XX:MaxPermSize=256m $JAVA_OPTS -Djava.awt.headless=true "
  * vi /opt/confluence/conf/server.xml
    * (~) Server port="8052"
    * (~) Connector … port="8050"
    * (+) <Connector port="8051" minSpareThreads="5" maxThreads="256" protocol="AJP/1.3" URIEncoding="UTF-8" />
  * vi /opt/confluence/confluence/WEB-INF/classes/confluence-init.properties
  * (~) confluence.home=/opt/confluence-data     
* On old system:
  * rsync -r /opt/confluence-data douala.openmrs.org:/tmp/
* On new system:
  * mv /tmp/confluence-data /opt
  * chown -R confluence.confluence /opt/confluence-data/
  * vi /opt/confluence-data/confluence.cfg.xml
    * (+)     <property name="hibernate.connection.isolation">2</property>
* MySQL
  * vi /etc/mysql/my.cnf … [mysqld] section
    * (+) character-set-server=utf8
    * (+) collation-server=utf8_bin
    * (~) max_allowed_packet=32M
  * service mysql restart
  * CREATE DATABASE confluence CHARACTER SET utf8 COLLATE utf8_bin;
  * GRANT ALL PRIVILEGES ON confluence.* TO 'confluenceuser'@'localhost' IDENTIFIED BY 'confluencepass';
  * Export & source db from old to new system
    * old system: mysqldump confluence -u root -p | ssh yourusername@douala.openmrs.org "cat > /tmp/dbdump.sql"
    * new system: mysql -p -u root confluence < /tmp/dbdump.sql
* disable mail for testing purposes
  * SELECT * FROM BANDANA WHERE BANDANAKEY = 'atlassian.confluence.smtp.mail.accounts';
  * DELETE FROM BANDANA WHERE BANDANAKEY = 'atlassian.confluence.smtp.mail.accounts';
  * DELETE FROM BANDANA WHERE BANDANAKEY = 'atlassian.confluence.space.mailaccounts';
* Start Confluence
  * /opt/confluence/bin/startup.sh
  * Pray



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
