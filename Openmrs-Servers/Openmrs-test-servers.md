Name   |Owner|Purpose|Location
-------|-----|-------|------
devtest01|Darius Jazayeri|Ref-app Automated functional tests|XSEDE
devtest02(aka qa-refapp)|Darius Jazayeri|Ref-app manual functional tests|XSEDE
devtest03|Darius Jazayeri|Ebola response development|XSEDE
devtest04|Rafal Korytkowski|2.x testing + Android Client|XSEDE
devtest05|Suranga Nath Kasthurirathne|FHIR module testing|XSEDE
qa01|N/A|?|XSEDE
int01(aka int-platform)|Wyclif Luyima|Platform integration testing|XSEDE
uat01(aka uat-platform)|Maurya Kummamuru|OpenMRS 2.2 testing|XSEDE


???  Metadata Builder Environment



Request new environments
Details: <https://talk.openmrs.org/t/shifting-to-using-the-correct-environments-for-testing/2070/3>


Web address|Interim Alias (requested Alias)
-----------|-------------
int-platform.openmrs.org | int01
qa-platform.openmrs.org | N/A (qa02)
uat-platform.openmrs.org | uat01
int-refapp.openmrs.org | N/A (devtest01)
qa-refapp.openmrs.org | devtest02
uat-refapp.openmrs.org | N/A (uat02)

# Setup 

* apt-get install tomcat7 tomcat7-admin
* iptables -A INPUT -p tcp -d 149.165.228.159 --dport 8080 -j ACCEPT
* iptables-save

