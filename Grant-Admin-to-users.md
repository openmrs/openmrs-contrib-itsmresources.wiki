
For Jira and Confluence, ensure you have access to a user that can [manage user permissions](Grant-User-Management-Admin). 


## OpenMRS ID / LDAP (Jira, confluence, Atlas)

 - Admin Group for JIRA: jira-administrators
 - Admin Group for Confluence: confluence-administrators
 - Admin Group for Atlas: atlas-administrators

### Keycloak

TBD


### Legacy way - ID dashboard and Formage

Use [formage](https://id.openmrs.org/panel/model/user/) to add groups into our users.
  - Go to https://id.openmrs.org/panel/model/user  and log in (you will need to do this twice).
  - Enter the user’s OpenMRS ID into the search box
  - Click the “Edit” button
  - Go down to the Groups list, it is the last set of fields. Click the “Add Item”, once per group you want to add.
  - Finally, click the Save button located at the bottom of the page.

Please use formage <https://id.openmrs.org/panel/model/user/> to make these changes. It has a hook to update LDAP. Details in [Service-ID-Dashboard](Service-ID-Dashboard)


## Standalone systems

  - Talk/discourse uses authentication from OpenMRS ID, but admin is granted from within the system
  - [Bamboo](Grant-Bamboo-Access) has local users, completely isolated from OpenMRS ID. Just create a local user
  - [Wordpress](Grant-Wordpress-Access) has local users, completely isolated from OpenMRS ID 