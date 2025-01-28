
## Via OpenMRS ID / LDAP (Jira, confluence, Atlas)

First, ensure you have access to a user that can [manage user permissions](Grant-User-Management-Admin). 

 - Admin Group for JIRA: `jira-administrators`
 - Admin Group for Confluence: `confluence-administrators`
 - Admin Group for Atlas: `atlas-administrators`

Follow the same instructions on how to [grant access via OpenMRS ID/ldap](Grant-Access-new-users)

## Standalone systems

  - Talk/discourse uses authentication from OpenMRS ID, but admin is granted from within the system
  - [Bamboo](Grant-Bamboo-Access) has local users, completely isolated from OpenMRS ID. Just create a local user
  - [Wordpress](Grant-Wordpress-Access) has local users, completely isolated from OpenMRS ID 