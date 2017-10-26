# Description of the service
Maven repository for all OpenMRS artifacts including modules, wars, standalones. It is designated for developers and CIs.

# How to access it
The service should not be accessed by clients directly rather than through [redirects](Service-Redirects) (in case we switch a provider in the future). There are a couple of redirects configured for clients:

1. Artifactory UI: <https://mavenrepo.openmrs.org/> -> <https://openmrs.jfrog.io>
Redirects, which can be utilized by maven:
2. Fetching any artifacts: <http://mavenrepo.openmrs.org/nexus/content/repositories/public> -> <https://openmrs.jfrog.io/openmrs/public>
3. Deploying snapshots: <http://mavenrepo-stg.openmrs.org/nexus/content/repositories/snapshots> -> <https://openmrs.jfrog.io/openmrs/snapshots>
4. Deploying module releases: <http://mavenrepo-stg.openmrs.org/nexus/content/repositories/modules> -> <https://openmrs.jfrog.io/openmrs/modules>
5. Deploying releases: <http://mavenrepo-stg.openmrs.org/nexus/content/repositories/releases> -> <https://openmrs.jfrog.io/openmrs/releases>
6. Deploying contrib releases: <http://mavenrepo-stg.openmrs.org/nexus/content/repositories/contrib> -> <https://openmrs.jfrog.io/openmrs/contrib>
7. Deploying thirdparty releases: <http://mavenrepo-stg.openmrs.org/nexus/content/repositories/thirdparty> -> <https://openmrs.jfrog.io/openmrs/thirdparty>

# User management
User management is not integrated with OpenMRS ID and must be done manually on the Artifactory. Here are some guidelines:

1. Users can request an account via helpdesk after getting some thumbs up votes on a thread talk.
2. Users can be added by admins from <https://openmrs.jfrog.io/openmrs/webapp/#/admin/security/users>
3. User names should match OpenMRS IDs.
4. Admins should have a dedicated admin account with "-admin" suffix and use a regular account for deployment purposes.
5. There are 3 groups of regular users. First is _Modules_, who can deploy modules, the second is _Snapshots_, who can deploy snapshots, the third is _Anything_, who can deploy any type of artifacts. Most users will need to be assigned to _Modules_ and _Snapshots_. Only some users, who do OpenMRS core and platform releases, will need to be assigned to _Anything_.

# Bintray integration
Artifactory is integrated with our Bintray account so that any modules deployed to Artifactory are automatically published to Bintray under the omod repository.