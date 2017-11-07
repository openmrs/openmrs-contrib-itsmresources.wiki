Servers generated from terraform can be found in <https://docs.openmrs.org/infrastructure/vms.html>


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
  - **Memory**: 8 GB
  - **Storage**: 64 GB
- **Configuration**:
  - **Backup**: NA
  - **Provisioner**: Manual
  - **Automation**: Ansible and puppet. 
  - **Swap**: Manually configured. 

### bafoussam.openmrs.org
- **Hostname:** gw83.iu.xsede.org
- **IPs:**
  - 149.165.228.48
  - 149.165.228.72
  - 149.165.228.74
  - 149.165.228.76
  - 149.165.228.78
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Modulus (Tomcat)
  - Redirects (Apache)
  - Resources (Apache)
  - Atlas (Apache)
- **DNS:**
  - modules.openmrs.org (149.165.228.74)
  - redirect.openmrs.org (149.165.228.76)
  - om.rs (149.165.228.76)
  - errors.openmrs.org (149.165.228.76)
  - atlas.openmrs.org (149.165.228.78)
  - mavenrepo.openmrs.org(149.165.228.76)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 8GB
  - **Storage**: 128GB
- **Configuration**:
  - **Backup**: Not configured.
  - **Provisioner**: Manual
  - **Automation**: Partial Ansible. 
  - **Swap**: ? 

### bafut.openmrs.org
- **Hostname:** gw108.iu.xsede.org
- **IPs:** 149.165.228.106
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Bamboo Remote agent #2
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 8GB
  - **Storage**: 64GB
- **Configuration**:
  - **Backup**: NA
  - **Provisioner**: Manual
  - **Automation**: Ansible and puppet
  - **Swap**: Manually configured

### bamenda.openmrs.org
- **Hostname:** gw81.iu.xsede.org
- **IPs:**
  - 149.165.228.46
  - 149.165.228.68
  - 149.165.228.70
- **OS:** Ubuntu 12.04 LTS
- **Applications:**
  - Confluence
- **DNS:**
  - wiki.openmrs.org (149.165.228.68)
- **Specifications**:
  - **CPU**: 4
  - **Memory**: 12GB
  - **Storage**: 128GB
- **Configuration**:
  - **Backup**: Not configured.
  - **Provisioner**: Manual
  - **Automation**: Partial Ansible. 
  - **Swap**: Manually configured

### banyo.openmrs.org
- **Hostname:** gw79.iu.xsede.org
- **IPs:**
  - 149.165.228.44
  - 149.165.228.60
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
- **Configuration**:
  - **Backup**: Not configured.
  - **Provisioner**: Manual
  - **Automation**: Partial Ansible. 
  - **Swap**: Manually configured

### batouri.openmrs.org
- **Hostname:** gw116.iu.xsede.org
- **IPs:**
  - 149.165.228.114
  - 149.165.228.62
  - 149.165.228.64
  - 149.165.228.66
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
- **Configuration**:
  - **Backup**: Configured for ID and ldap.
  - **Provisioner**: Manual
  - **Automation**: Partial Ansible. 
  - **Swap**: ??

## Digital Ocean

### ndu.openmrs.org
- **Hostname:** ndu.openmrs.org
- **IPs:** 104.236.202.124
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Chat Bots
- **DNS:**
  - None
- **Specifications**:
  - **CPU**: 1
  - **Memory**: 0.5GB
  - **Storage**: 20GB
- **Configuration**:
  - **Backup**: NA.
  - **Provisioner**: Manual
  - **Automation**: Partial Ansible. 
  - **Swap**: ??

### talk.openmrs.org
_Note: Swap enabled_
- **Hostname:** talk.openmrs.org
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
- **Configuration**:
  - **Backup**: Configured on application
  - **Provisioner**: Manual
  - **Automation**: Partial Ansible. 
  - **Swap**: ??


## Jetstream

### garissa.openmrs.org
_Note: This is a docker host only for refapp environments, and it's completely created by ansible. Do not add services with state._
- **Hostname:** garissa
- **IPs:** 149.165.172.11
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - OpenMRS (test and QA environments)
  - OpenMRS demo
- **DNS**:
  - demo.openmrs.org
  - modules-refapp.openmrs.org
  - qa-refapp.openmrs.org
  - uat-refapp.openmrs.org
  - msf.openmrs.org
- **Specifications**:
  - **CPU**: 6
  - **Memory**: 16GB
  - **Storage**: 60GB
- **Configuration**:
  - **Backup**: NA
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.

### melong.openmrs.org
- **Hostname:** melong.openmrs.org
- **IPs:** 149.165.168.255
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - JIRA (new WIP)
- **DNS**:
  - issues-new.openmrs.org
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB
  - **Data Storage**: 40GB
- **Configuration**:
  - **Backup**: ??
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.


### menji.openmrs.org
- **Hostname:** menji.openmrs.org
- **IPs:** 149.165.169.4
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Confluence (new WIP)
- **DNS**:
  - wiki-new.openmrs.org
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB
  - **Data Storage**: 40GB
- **Configuration**:
  - **Backup**: ??
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.

### meru.openmrs.org
- **Hostname:** meru.openmrs.org
- **IPs:** 149.165.157.196
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - OpenHIM
- **DNS**:
  - openhim.openmrs.org
  - openhim-api.openmrs.org
  - openhim-core.openmrs.org
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB
  - **Data Storage**: 20GB
- **Configuration**:
  - **Backup**: Configured. 
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.

### nairobi.openmrs.org
- **Hostname:** nairobi.openmrs.org
- **IPs:** 149.165.168.85
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - OCL api
  - OCL web
- **DNS**:
  - openconceptlab.org
  - www.openconceptlab.org
  - api.openconceptlab.org
  - flower.openconceptlab.org
- **Specifications**:
  - **CPU**: 6
  - **Memory**: 16GB
  - **Storage**: 60GB
  - **Data Storage**: 60GB
- **Configuration**:
  - **Backup**: Configured. 
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.

### thika.openmrs.org
- **Hostname:** thika.openmrs.org
- **IPs:** 129.114.17.59
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Quiz Grader
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB
- **Configuration**:
  - **Backup**: NA. 
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.

### watamu.openmrs.org
- **Hostname:** watamu
- **IPS:** 129.114.104.70
- **OS:** Ubuntu 16.04 LTS
- **DNS:**
  - addons.openmrs.org
- **Applications:**
  - Addons
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB
- **Configuration**:
  - **Backup**: Available. 
  - **Provisioner**: Terraform
  - **Automation**: Fully Ansible. 
  - **Swap**: None.

## osuosl

### tiko.openmrs.org
_Note: We have limited SSH to this machine <https://munin.osuosl.org/osuosl.org/openmrs.osuosl.org/index.html>_
- **Hostname:** openmrs.osuosl.org
- **IPs:** 140.211.167.208
- **OS:** Centos 5.8 (!)
- **Applications:**
  - SVN
  - IRC bots
- **DNS:**
  - svn.openmrs.org

### web1.openmrs.org
_Note: We don't have SSH access to this machine, and it's shared_
- **Hostname:** web1.osuosl.org
- **IPs:** 140.211.167.209
- **OS:** ?
- **Applications:**
  - Planet
- **DNS:**
  - planet.openmrs.org

### notes.openmrs.org
_Note: We don't have SSH access to this machine, and it's shared_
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


### blogs.openmrs.org
- **Hostname:**
- **IPS:**
- **OS:**
- **Applications:**
  - Wordpress (blogs)


# Staging
## XSEDE

### dschang.openmrs.org
- **Hostname:** gw82.iu.xsede.org
- **IPs:** 149.165.228.47
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - Modulus (Tomcat)
  - Redirects (Apache)
  - Resources (Apache)
  - Atlas (Apache)
- **DNS:**
  - modules-stg.openmrs.org (149.165.228.75)
  - redirect-stg.openmrs.org (149.165.228.77)
  - resources-stg.openmrs.org (149.165.228.79)
  - errors-stg.openmrs.org (149.165.228.77)
  - atlas-stg.openmrs.org (149.165.228.79)
  - mavenrepo-stg.openmrs.org (149.165.228.77) - redirect
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 8GB
  - **Storage**: 128GB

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

## Jetstream

### lamu.openmrs.org
_Note: This is a docker host, and it's completely created by ansible. Infra was created by terraform_
- **Hostname:** lamu
- **IPS:** 129.114.18.89
- **OS:** Ubuntu 16.04 LTS
- **DNS:**
  - addons-stg.openmrs.org
- **Applications:**
  - Addons-stg (soon to replace modulus)
- **Specifications**:
  - **CPU**: 2
  - **Memory**: 4GB
  - **Storage**: 20GB

### nakuru.openmrs.org
- **Hostname:** nakuru.openmrs.org
- **IPs:** 149.165.157.84
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - OCL api
  - OCL web
- **DNS**:
  - staging.openconceptlab.org
  - api.staging.openconceptlab.org
  - flower.staging.openconceptlab.org
- **Specifications**:
  - **CPU**: 6
  - **Memory**: 16GB
  - **Storage**: 60GB
  - **Data Storage**: 60GB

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

## Jetstream

### narok.openmrs.org
- **Hostname:** narok.openmrs.org
- **IPs:** 149.165.157.171
- **OS:** Ubuntu 16.04 LTS
- **Applications:**
  - OCL api
  - OCL web
- **DNS**:
  - qa.openconceptlab.org
  - api.qa.openconceptlab.org
  - flower.qa.openconceptlab.org
- **Specifications**:
  - **CPU**: 6
  - **Memory**: 16GB
  - **Storage**: 60GB
  - **Data Storage**: 20GB