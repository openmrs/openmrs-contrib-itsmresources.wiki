# Location
  - Staging:
    - Server: dimako/XSEDE
    - Agents: None
  - Production:
    - Server: banyo/XSEDE
    - Agents: bafia/XSEDE and bafut/XSEDE (each one has 2 agents services running, each one runnning as separate user (to avoid problems on m2 cache and other user-based caches). _Agents are completely automated, using ansible and puppet_

_Note: This service might migrate in the future <https://talk.openmrs.org/t/replacing-bamboo-with-travis-ci/8461/>_

_Note 2: Users are managed in [Bamboo](https://ci.openmrs.org/admin/user/viewUsers.action), with no integration whatoever with OpenMRS_

# License
Free license renewed every year.

# Description of the service
Continuous Integration tool.

# How to access it
 - <http://ci-stg.openmrs.org/>
 - <http://ci.openmrs.org/>

(Agents are not accessible from any screen. The can be seen connected to Bamboo on <https://ci.openmrs.org/admin/agent/configureAgents!default.action>).

# How to restart it

## Server
`$ sudo service bamboo start`

Apache is in front of Bamboo Server, so it might take a while to see the change in your browser.

If Bamboo Server is down for more than one hour, the agents need to be restarted as well.

## Agents

To check which agents are running:
```
$ ps aux | fgrep bamboo.home
```
There should be two java processes, one using bamboo_agent_1 and another one using bamboo_agent_2. 


To see the logs:
```
$ tail -f ~/bamboo-agent/atlassian-bamboo-agent.log  # wrapper logs
$ tail -f ~/bamboo-agent/logs/atlassian-bamboo.log   # agent logs
```

Bamboo server machine has firewall configured to only accept the two IPs from bamboo agents. 
Agent authentication is currently disabled. 

```
$ sudo su - bamboo-agent-1
$ ./bamboo-agent/bin/bamboo-agent.sh restart

$ sudo su - bamboo-agent-2
$ ./bamboo-agent/bin/bamboo-agent.sh restart
```
Always use 'su -' instead of 'su', otherwise npm based builds will start failing due to https://github.com/npm/npm/issues/7563


# Machine setup

The server was setup manually.
The agents are a mix of ansible and puppet from <https://github.com/openmrs/openmrs-contrib-bambooagent>

## Server
```
cd /tmp
wget http://www.atlassian.com/software/bamboo/downloads/binary/atlassian-bamboo-5.7.2.tar.gz
tar -xvf /tmp/atlassian-bamboo-*.tar.gz
mv /tmp/atlassian-bamboo-* /opt
adduser bamboo
passwd -d bamboo
# chown -R bamboo.bamboo /opt/atlassian-bamboo-*
mkdir /opt/bamboo/lib
cp /tmp/mysql-connector-java-5.1.22/mysql-connector-java-5.1.22-bin.jar /opt/bamboo/lib/
# mkdir /opt/bamboo-home
# chown -R bamboo.bamboo /opt/bamboo-home
ln -s /opt/atlassian-bamboo-4.3.1 /opt/bamboo
chown -R bamboo.bamboo /opt/bamboo
apt-get install openjdk-7-jdk git-svn subversion maven2
vi /opt/bamboo/webapp/WEB-INF/classes
(~) bamboo.home=/opt/bamboo-home
mkdir /opt/www; mkdir /opt/www/ci-stg.openmrs.org/
create /etc/apache2/sites-available/ci-stg.openmrs.org
```

Firewall Rules for Bamboo CI**
 - open port 54663 for remote agents (only for the right IPs). 



## Agents

  - Install latest puppet 3.x
```
# wget http://apt.puppetlabs.com/puppetlabs-release-precise.deb
# dpkg -i puppetlabs-release-precise.deb
# apt-get update
# apt-get install puppet
```
- Follow https://github.com/openmrs/openmrs-contrib-bambooagent readme file
- Approve agents on the CI server


# Logs location

## Server
_/opt/atlassian-bamboo-5.7.2/logs_

## Agents
_/home/bamboo-agent-1/bamboo-agent/logs_
_/home/bamboo-agent-2/bamboo-agent/logs_
