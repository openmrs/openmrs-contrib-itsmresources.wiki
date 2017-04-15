Name|Alias|Purpose|Owner
-----------|-------------|------|------
int01|int-platform.openmrs.org|OpenMRS Platform Automated Integration Tests - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=26083332)|
garissa(docker)|qa-refapp.openmrs.org |OpenMRS RefApp Manual QA Testing - [Deploy to Manual Test Server](https://ci.openmrs.org/browse/REFAPP-OMODDISTRO)|
garissa(docker)|modules-refapp.openmrs.org |Community modules in Reference Application - [Redeploy modules-refapp](https://ci.openmrs.org/browse/REFAPP-RM)|
uat01|uat-platform.openmrs.org| OpenMRS Platform Release Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=64126977)|
garissa(docker)|uat-refapp.openmrs.org| OpenMRS RefApp Release Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=82313217)|
dev01||Old qa01 (before moving to docker)
dev02||Old qa-refapp/int-refapp
dev03||OpenMRS development Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=46235651)|Darius
dev04||OpenMRS development Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=56721409)|Rafal

Related to <https://wiki.openmrs.org/x/-oO8Bg>


# Setup on non-dockerised

* apt-get install tomcat7 tomcat7-admin
* iptables -A INPUT -p tcp -d 149.165.228.159 --dport 8080 -j ACCEPT
* iptables-save

