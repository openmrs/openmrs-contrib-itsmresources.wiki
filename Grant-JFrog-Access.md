By default, JFrog access should _not_ be granted. 


<https://talk.openmrs.org/t/urgent-maven-repo-credentials/19290/1>



1. Users can request an account via helpdesk if they will be releasing something outside Bamboo. 
2. Users can be added by admins from <https://openmrs.jfrog.io/openmrs/webapp/#/admin/security/users>
3. User names should match OpenMRS IDs.
4. Admins should have a dedicated admin account with "-admin" suffix and use a regular account for deployment purposes.
5. There are 3 groups of regular users. First is _Modules_, who can deploy modules, the second is _Snapshots_, who can deploy snapshots, the third is _Anything_, who can deploy any type of artifacts. Most users will need to be assigned to _Modules_ and _Snapshots_. Only some users, who do OpenMRS core and platform releases, will need to be assigned to _Anything_.