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

# How to manually make someone a maintainer of a module

Since this feature is broken in the UI, and we're going away from this application, you may want to do this manually.

1. ssh modules.openmrs.org
2. ssh -u root -p
    - this password is available in the ITSM team lastpass
3. To find the primary key of the module you want to modify, go through the modulus UI and get it from the URI of the show module page
    - e.g. https://modules.openmrs.org/#/show/207/openmrs-fhir-module => 207
4. To find the primary key of the user you want to make a maintainer, `select id from user where username = 'darius';`
5. `insert into module_user (module_maintainers_id, user_id) values (:module_pk, :user_pk_);`