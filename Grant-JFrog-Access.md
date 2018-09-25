By default, JFrog access should _not_ be granted. 
<https://talk.openmrs.org/t/urgent-maven-repo-credentials/19290/1>

If a person wants to do a community release, it's better to grant [Bamboo access](Grant-Bamboo-Access). Our wiki has docs on [how to configure a new Bamboo release](https://wiki.openmrs.org/x/qoDTAw) and [how to use the Bamboo release](https://wiki.openmrs.org/x/i4DTAw)

If it's a team/organisation, it would be ideal to attempt to [setup their CI to release](https://wiki.openmrs.org/x/L4PJCw). 


If a user has the desire (and there's a justification) to have a personal account in JFrog:

1. Users can be added by admins from <https://openmrs.jfrog.io/openmrs/webapp/#/admin/security/users>
2. User names should match OpenMRS IDs.
3. Admins should have a dedicated admin account with "-admin" suffix and use a regular account for deployment purposes.
4. There are 3 groups of regular users. First is _Modules_, who can deploy modules, the second is _Snapshots_, who can deploy snapshots, the third is _Anything_, who can deploy any type of artifacts. Most users will need to be assigned to _Modules_ and _Snapshots_. Only some users, who do OpenMRS core and platform releases, will need to be assigned to _Anything_.