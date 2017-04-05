Name|Alias|Purpose|Owner
-----------|-------------|------|------
int01|int-platform.openmrs.org|OpenMRS Platform Automated Integration Tests - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=26083332)|
garissa(docker)|qa-refapp.openmrs.org |OpenMRS RefApp Manual QA Testing - [Deploy to Manual Test Server](https://ci.openmrs.org/browse/REFAPP-OMODDISTRO)|
garissa(docker)|modules-refapp.openmrs.org |Community modules in Reference Application - [Redeploy modules-refapp](https://ci.openmrs.org/browse/REFAPP-RM)|
uat01|uat-platform.openmrs.org| OpenMRS Platform Release Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=64126977)|
uat02|uat-refapp.openmrs.org| OpenMRS RefApp Release Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=82313217)|
dev01||Old qa01 (before moving to docker)
dev02||Old qa-refapp/int-refapp
dev03||OpenMRS development Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=46235651)|Darius
dev04||OpenMRS development Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=56721409)|Rafal

Related to <https://talk.openmrs.org/t/why-uat-platform-is-being-deployed-from-refappdistro-in-bamboo/8708/3>
int-refapp.openmrs.org not used anymore? <https://talk.openmrs.org/t/we-have-a-qa-refapp-server-lets-use-it-for-manual-testing/9652/4>
<https://issues.openmrs.org/browse/ITSM-3976> 
<https://talk.openmrs.org/t/qa-refapp-not-inline-with-ra-2-6/10821>
<https://talk.openmrs.org/t/shifting-to-using-the-correct-environments-for-testing/2070/3>


# Setup on non-dockerised

* apt-get install tomcat7 tomcat7-admin
* iptables -A INPUT -p tcp -d 149.165.228.159 --dport 8080 -j ACCEPT
* iptables-save

