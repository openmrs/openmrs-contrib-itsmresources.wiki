# Location
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# How to access it
  - <http://demo.openmrs.org>
  - <https://demo-stg.openmrs.org>

_Note: Production server needs to be rebuilt. Cintia did copy some tomcat 7.0.73 jars into an apt-get installed tomcat to get demo working<https://talk.openmrs.org/t/process-to-update-the-demo-server/8692/>, and that can never be reproduced_

# Builds
  - [Bamboo Deployment to Staging](https://ci.openmrs.org/deploy/viewEnvironment.action?id=78839810)
  - [Bamboo Deployment to Production](https://ci.openmrs.org/deploy/viewEnvironment.action?id=45056002)
  - [Twice-a-day database reset](https://ci.openmrs.org/browse/DEMO-DEMODB)

Demo data appears to be <https://wiki.openmrs.org/display/RES/Demo+Data>

# Restarting service
`sudo service tomcat7 restart`

Logs in `/var/log/tomcat7/catalina.out`

DB reset is called from `/opt/scripts/dbreset/demo_db_reload.sh`. Use `/opt/scripts/dbreset/backup-openmrs.sh` to dump the database to `openmrs.sql` file. 

_Note: tomcat is shared with other services_

# Setup 

* OS
  * apt-get install unzip
  * add-apt-repository ppa:openjdk-r/ppa
  * apt-get update
  * apt-get install openjdk-8-jre-headless
  * update-alternatives --config javac # pick java 8

* Install Tomcat7
  * apt-get install tomcat7 tomcat7-admin
  * vi /etc/tomcat7/tomcat-users.xml
    * (+)  <role rolename="manager-gui"/>
    * (+) <role rolename="manager-script"/>
    * (+)  <user username="openmrs" password="(password)" roles="manager-gui,manager-script"/>
  * confirm `vim /etc/default/tomcat7` has the right java path
  * service tomcat7 restart
  * Configure Apache
    * mkdir /opt/www/demo.openmrs.org
    * vi /etc/apache2/sites-available/demo.openmrs.org
    * a2ensite demo-stg.openmrs.org
    * service apache2 reload
* Install OpenMRS
  * cd /tmp 
  * wget https://wiki.openmrs.org/download/attachments/5047323/demo-1.9.0.sql.zip
  * unzip /tmp/demo-1.9.0.sql.zip
  * mv /tmp/demo-1.9.0.sql.zip /opt/scripts
  * mysql -u root -p
  * sql> create database openmrs default character set utf8;
  * sql> use openmrs;
  * sql> source demo-1.9.0.sql
  * mkdir /usr/share/tomcat7/.OpenMRS
  * chown tomcat7.tomcat7 /usr/share/tomcat7/.OpenMRS
* Deploy war
  * Run install wizard
    * vi /usr/share/tomcat7/.OpenMRS/openmrs-runtime.properties
     * (+) custom.messages=/opt/scripts/demo-messages.properties
     * (~) auto_update_database=true
    * vi /opt/scripts/demo-messages.properties
      * (+) welcome=Welcome to OpenMRS. Demo username: admin - Password: Admin123
      * (+) require.login=Demo username: admin - Password: Admin123
* Install modules as listed in release notes. wget to /usr/share/tomcat7/.OpenMRS/modules

* Move/install scripts
  * mkdir /opt/scripts
* Move from previous platform
