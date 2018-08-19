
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
(This server is going to be terminated soon)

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

### openmrs1.osuosl.org
_Note: We have limited SSH to this machine <https://munin.osuosl.org/osuosl.org/openmrs1.osuosl.org/index.html>_
- **Hostname:** openmrs1.osuosl.org
- **Applications:**
  - SVN
  - IRC bots
- **DNS:**
  - svn.openmrs.org

### web2.openmrs.org
_Note: We don't have SSH access to this machine, and it's shared_
- **Applications:**
  - Planet
- **DNS:**
  - planet.openmrs.org

### etherpad.osuosl.org
_Note: We don't have SSH access to this machine, and it's shared_
- **Applications:**
  - Etherpad
- **DNS:**
  - test-notes.openmrs.org
  - notes.openmrs.org