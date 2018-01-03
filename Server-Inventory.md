
# Jetstream


**Automated documentation for Jetstream servers can be found in <https://docs.openmrs.org/infrastructure/vms.html>**



***


# Production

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
