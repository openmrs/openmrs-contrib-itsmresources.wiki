# Location
  - Staging: dschang/XSEDE
  - Production: bafoussam/XSEDE

# License
No license (in-house).

# Description of the service
In-house made software to upload and download Openmrs modules. <https://github.com/openmrs/openmrs-contrib-modulus>
Being migrated to <https://talk.openmrs.org/t/replacing-modulus-design-thoughts/9619> add-ons. 

# How to access it
  - <https://modules.openmrs.org/>
  - <https://modules-stg.openmrs.org/>

# How to restart it
`sudo service tomcat restart`

# How to upgrade it
Via bamboo deployments:
  - for Modulus Core: https://ci.openmrs.org/deploy/viewDeploymentProjectEnvironments.action?id=28344321
  - for Modulus UI: https://ci.openmrs.org/deploy/viewDeploymentProjectEnvironments.action?id=29655041

# How to setup
<https://wiki.openmrs.org/display/projects/How+to+install+Modulus+and+Modulus+UI>

# Logs location
- /var/log/tomcat7/catalina.out
