Name|Alias|Purpose|Owner
-----------|-------------|------|------
int01|int-platform.openmrs.org|OpenMRS Platform Automated Integration Tests - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=26083332)|
int02|int-refapp.openmrs.org|OpenMRS RefApp Automated Integration Tests - [Deploy to Automated Functional Test Server ](https://ci.openmrs.org/browse/REFAPP-OMODDISTRO)
qa01|qa-refapp.openmrs.org |OpenMRS RefApp Manual QA Testing - [Deploy to Manual Test Server](https://ci.openmrs.org/browse/REFAPP-OMODDISTRO)|
uat01|uat-platform.openmrs.org| OpenMRS Platform Release Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=64126977)|
uat02|uat-refapp.openmrs.org| OpenMRS RefApp Release Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=82313217)|
dev03||OpenMRS development Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=46235651)|Darius
dev04||OpenMRS development Testing - [Bamboo Deploy](https://ci.openmrs.org/deploy/viewEnvironment.action?id=56721409)|Rafal

Related to <https://talk.openmrs.org/t/why-uat-platform-is-being-deployed-from-refappdistro-in-bamboo/8708/3>
int-refapp.openmrs.org not used anymore? <https://talk.openmrs.org/t/we-have-a-qa-refapp-server-lets-use-it-for-manual-testing/9652/4>


## Requested new machines
Name|Alias|Purpose|Owner
-----------|-------------|------|------
qa02|qa-platform.openmrs.org |OpenMRS Platform Manual QA Testing|

Details: <https://talk.openmrs.org/t/shifting-to-using-the-correct-environments-for-testing/2070/3>


# Setup 

* apt-get install tomcat7 tomcat7-admin
* iptables -A INPUT -p tcp -d 149.165.228.159 --dport 8080 -j ACCEPT
* iptables-save

