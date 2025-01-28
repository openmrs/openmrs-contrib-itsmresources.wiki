
For Jira and Confluence, ensure you have access to a user that can [manage user permissions](Grant-User-Management-Admin). 




# Keycloak

 - Admin Group for JIRA: jira-administrators
 - Admin Group for Confluence: confluence-administrators
 - Admin Group for Atlas: atlas-administrators

  - Add them to talk admin

Bamboo is not connected to OpenmrsID, and rather has local users.


# Legacy way - ID dashboard and Formage

To add all you need to do is update [formage](https://id.openmrs.org/panel/model/user/), our user management system for ID Dashboard.
  - Go to https://id.openmrs.org/panel/model/user  and log in (you will need to do this twice).
  - Enter the user’s OpenMRS ID into the search box
  - Click the “Edit” button
  - Go down to the Groups list, it is the last set of fields. Click the “Add Item”, once per group you want to add.
  - Finally, click the Save button located at the bottom of the page.

Please use formage <https://id.openmrs.org/panel/model/user/> to make these changes. It has a hook to update LDAP. Details in [Service-ID-Dashboard](Service-ID-Dashboard)