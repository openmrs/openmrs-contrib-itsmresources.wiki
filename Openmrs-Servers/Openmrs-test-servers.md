Name|Alias|Purpose
-----------|-------------|------
int01|int-platform.openmrs.org|OpenMRS Platform Automated Integration Tests|
garissa(docker)|qa-refapp.openmrs.org |OpenMRS RefApp Manual QA Testing|
garissa(docker)|modules-refapp.openmrs.org |Community modules in Reference Application|Daniel
uat01|uat-platform.openmrs.org| OpenMRS Platform Release Testing |
garissa(docker)|uat-refapp.openmrs.org| OpenMRS RefApp Release Testing|
uat02||old uat-platform 
dev00|mdsbuilder.openmrs.org|Metadata Sharing Builder
dev01||Old qa01 (before moving to docker)
dev02||Old qa-refapp/int-refapp
dev03||OpenMRS development Testing
dev04||OpenMRS development Testing


Related to <https://wiki.openmrs.org/x/-oO8Bg>


# Setup on non-dockerised

* apt-get install tomcat7 tomcat7-admin
* iptables -A INPUT -p tcp -d 149.165.228.159 --dport 8080 -j ACCEPT
* iptables-save

