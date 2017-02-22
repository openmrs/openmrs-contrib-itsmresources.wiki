# Production

## XSEDE

### bafia.openmrs.org
- **Hostname:** gw107.iu.xsede.org
- **IPs:** 149.165.228.105
- **OS:** Ubuntu 16.04 LTS
- **Applications:** 
  - Bamboo Remote agent #1
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 4 
  - **Memory**: 4 GB
  - **Storage**: 64 GB
  - **Cost 1y DO**: 480


### bafoussam.openmrs.org
- **Hostname:** gw83.iu.xsede.org
- **IPs:** 149.165.228.48
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Openmrs Demo (Tomcat)
  - Modulus (Tomcat)
  - Redirects (Apache)
  - Resources (Apache)
  - Atlas (Apache)
- **DNS:**
  - demo.openmrs.org (149.165.228.72)
  - modules.openmrs.org (149.165.228.74)
  - redirect.openmrs.org (149.165.228.76)
  - om.rs (149.165.228.76)
  - resources.openmrs.org (149.165.228.78)
  - errors.openmrs.org (149.165.228.76) 
  - atlas.openmrs.org (149.165.228.48)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 8GB
  - **Storage**: 128GB
  - **Cost 1y DO**:

### bafut.openmrs.org
- **Hostname:** gw108.iu.xsede.org
- **IPs:** 149.165.228.106
- **OS:** Ubuntu 14.04 LTS
- **Applications:**
  - Bamboo Remote agent #2
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 4GB
  - **Storage**: 64GB
  - **Cost 1y DO**: 480

### bamenda.openmrs.org
- **Hostname:** gw81.iu.xsede.org
- **IPs:** 149.165.228.46
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Confluence
  - Nexus
- **DNS:**
  - wiki.openmrs.org (149.165.228.68)
  - mavenrepo.openmrs.org (149.165.228.70)
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 12GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 1920

### banyo.openmrs.org
- **Hostname:** gw79.iu.xsede.org
- **IPs:** 149.165.228.44
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Bamboo
  - Sonar
- **DNS:**
  - ci.openmrs.org (149.165.228.60)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 8GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 960

### batouri.openmrs.org
- **Hostname:** gw116.iu.xsede.org
- **IPs:** 149.165.228.114 
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - JIRA
  - ID Dashboard
  - OpenLDAP
  - Crowd
- **DNS:**
  - issues.openmrs.org (149.165.228.64)
  - id.openmrs.org (149.165.228.66)
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 8GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 960


### yaounde.openmrs.org
- **Hostname:** ?
- **IPs:** 149.165.228.180
- **OS:** Ubuntu 14.04 LTS
- **Applications:**
  - Rundeck (Soon)
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 480

## Digital Ocean

### elk.openmrs.org
- **Hostname:** ?
- **IPs:** 104.236.5.112 
- **OS:** Ubuntu 14.04 LTS
- **Applications:**
  - ELK stack
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 2GB
  - **Storage**: 40GB
  - **Cost 1y DO**: 240

### ndu.openmrs.org
- **Hostname:** ?
- **IPs:** 188.166.38.57 
- **OS:** Ubuntu 14.04 LTS
- **Applications:**
  - Chat Bots
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 1
  - **Memory**: 0.5GB
  - **Storage**: 20GB
  - **Cost 1y DO**: 60


### ndu-orig.openmrs.org
- **Hostname:** ?
- **IPs:** 188.166.38.57
- **OS:** 
- **Applications:**
  - ????
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 
  - **Memory**: 
  - **Storage**: 
  - **Cost 1y DO**: 


### talk.openmrs.org
- **Hostname:** ?
- **IPs:** 188.226.173.54 
- **OS:** Ubuntu 14.04 LTS
- **Applications:**
  - Discourse
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 2GB
  - **Storage**: 40GB
  - **Cost 1y DO**: 240

## Jetstream

### bungoma.openmrs.org
- **Hostname:** TG-ASC160035-bungoma
- **IPs:** 149.165.168.39 
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Confluence (Soon)
- **Specifications**:
  - **CPU**: 6
  - **Memory**: 16GB
  - **Storage**: 60GB
  - **Cost 1y DO**: 1920

### garissa.openmrs.org
- **Hostname:** TG-ASC160035-garissa
- **IPs:** 149.165.172.11 
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - JIRA (Soon)
- **Specifications**:
  - **CPU**: 6
  - **Memory**: 16GB
  - **Storage**: 60GB
  - **Cost 1y DO**: 1920

### lamu.openmrs.org
_Note: This is a docker host, and it's completely created by ansible. Swap was enabled manually following <https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04>_ 
- **Hostname:** lamu
- **IPS:** 129.114.18.89
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Demo (Soon to replace demo at XSEDE)
  - Addons-stg (soon to replace modulus)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB

### thika.openmrs.org
- **Hostname:** TG-ASC160035-thika
- **IPS:** 129.114.17.59
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Quiz Grader
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB

## osuosl

### tiko.openmrs.org
_Note: We don't have SSH access to that machine <https://munin.osuosl.org/osuosl.org/openmrs.osuosl.org/index.html>_
- **Hostname:** openmrs.osuosl.org
- **IPs:** 140.211.167.208 
- **OS:** ?
- **Applications:**
  - SVN
  - IRC bots
- **DNS:**
  - svn.openmrs.org

### tubah.openmrs.org
_Note: We don't have SSH access to that machine <https://munin.osuosl.org/osuosl.org/openmrs-java.osuosl.org/index.html>_
- **Hostname:** openmrs-java.osuosl.org
- **IPs:** 140.211.167.209
- **OS:** ?
- **Applications:**
  - ??????
- **DNS:**
  - ??????

### notes.openmrs.org
_Note: We don't have SSH access to that machine, and it's shared_
- **Hostname:** etherpad-lite.osuosl.org
- **IPs:** 140.211.15.8
- **OS:** ?
- **Applications:**
  - Etherpad
- **DNS:**
  - None

## Media Temple
_Note: Not controlled by ansible. SSH users defined in [media temple console](Provider-MediaTemple)_

### openmrs.org
- **Hostname:** n15.c09.mtsvc.net
- **IPS:** 
- **OS:** 
- **Applications:**
  - Wordpress (website)
- **Specifications**:
  - **CPU**: 
  - **Memory**: 
  - **Storage**: 


### blogs.openmrs.org
- **Hostname:** 
- **IPS:** 
- **OS:** 
- **Applications:**
  - 
- **Specifications**:
  - **CPU**: 
  - **Memory**: 
  - **Storage**: 


# Staging
## XSEDE

### dschang.openmrs.org
- **Hostname:** gw82.iu.xsede.org
- **IPs:** 149.165.228.47
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Openmrs Demo (Tomcat)
  - Modulus (Tomcat)
  - Redirects (Apache)
  - Resources (Apache)
  - Atlas (Apache)
- **DNS:**
  - demo-stg.openmrs.org (149.165.228.73)
  - modules-stg.openmrs.org (149.165.228.75)
  - redirect-stg.openmrs.org (149.165.228.77)
  - resources-stg.openmrs.org (149.165.228.79)
  - errors-stg.openmrs.org (149.165.228.77) 
  - atlas-stg.openmrs.org (149.165.228.79)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 8GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 960

### douala.openmrs.org
- **Hostname:** gw80.iu.xsede.org
- **IPs:** 149.165.228.45
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Confluence
  - Nexus
- **DNS:**
  - wiki-stg.openmrs.org (149.165.228.69)
  - mavenrepo-stg.openmrs.org (149.165.228.71)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 480

### dimako.openmrs.org
- **Hostname:** gw78.iu.xsede.org
- **IPs:** 149.165.228.43
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Bamboo
- **DNS:**
  - ci-stg.openmrs.org (149.165.228.61)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 480


### djoum.openmrs.org
- **Hostname:** gw121.iu.xsede.org
- **IPs:** 149.165.228.119 
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - JIRA
  - ID Dashboard
  - OpenLDAP
  - Crowd
- **DNS:**
  - issues-stg.openmrs.org (149.165.228.65)
  - id-stg.openmrs.org (149.165.228.67)
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 4GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 480


# Development
## XSEDE

### int01.openmrs.org
- **Hostname:** gw145.iu.xsede.org
- **IPs:** 149.165.228.158 
- **OS:** Ubuntu 14.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - int-platform.openmrs.org
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 12GB
  - **Storage**: 64GB
  - **Cost 1y DO**:


### int02.openmrs.org
- **Hostname:** gw65.iu.xsede.org
- **IPs:** 149.165.228.159
- **OS:** Ubuntu 12.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - int-refapp.openmrs.org 
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 50GB
  - **Cost 1y DO**: 480

### qa01.openmrs.org
- **Hostname:** gw25.iu.xsede.org
- **IPs:** 149.165.228.217
- **OS:** Ubuntu 12.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - qa-refapp.openmrs.org
- **Specifications**:
  - **CPU**:
  - **Memory**:
  - **Storage**:
  - **Cost 1y DO**:

### uat01.openmrs.org
- **Hostname:** gw152.iu.xsede.org
- **IPs:** 149.165.228.149
- **OS:** Ubuntu 14.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - uat-platform.openmrs.org
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 64GB
  - **Cost 1y DO**: 480

### uat02.openmrs.org
- **Hostname:** gw122.iu.xsede.org
- **IPs:** 149.165.228.120
- **OS:** Ubuntu 14.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - uat-refapp.openmrs.org
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 4GB
  - **Storage**: 128GB
  - **Cost 1y DO**: 480

### devtest00.openmrs.org
- **Hostname:** gw89.iu.xsede.org
- **IPs:** 149.165.228.86
- **OS:** Ubuntu 12.04 LTS
- **Applications:** 
  - OpenMRS - Metadata Builder Environment (mdsbuilder)
- **DNS:** 
  - mdsbuilder.openmrs.org
- **Specifications**:
  - **CPU**:
  - **Memory**:
  - **Storage**:
  - **Cost 1y DO**:

### devtest03.openmrs.org
- **Hostname:** gw92.iu.xsede.org
- **IPs:** 149.165.228.89
- **OS:** Ubuntu 14.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - None
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 50GB
  - **Cost 1y DO**: 480

### devtest04.openmrs.org
- **Hostname:** gw123.iu.xsede.org
- **IPs:** 149.165.228.121
- **OS:** Ubuntu 14.04 LTS
- **Applications:** 
  - OpenMRS - Test Environment
- **DNS:** 
  - None
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 50GB
  - **Cost 1y DO**: 480