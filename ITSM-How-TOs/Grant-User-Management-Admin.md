## Using Keycloak

We are now trialing using [Keycloak](Service-ID-Keycloak) to manage our users. 

1. Head to [Keycloak admin](https://id-new.openmrs.org/admin/) space and login with an admin user (_NOT_ OpenMRS ID)
1. In the `master` realm, go to Users
![](images/keycloak-user-management/01_users_list.png)
1. Create a new user, following the `<openmrsid>-admin` convention
![](images/keycloak-user-management/02_create_user.png)
1. Set a temporary passord for this user using the `Credentials` tab
![](images/keycloak-user-management/03_credentials_tab.png)
![](images/keycloak-user-management/04_create_credentials.png)
![](images/keycloak-user-management/05_saved_creds.png)
1. Add this user to the appropriate role mapping
![](images/keycloak-user-management/06_role_mapping.png)
![](images/keycloak-user-management/07_adding_role.png)
![](images/keycloak-user-management/08_both_roles.png)
1. Now send the username and temporary password
Instructions on how to manage users can be found in [how to grant admin to users](Grant-Admin-to-users) and [how to grant access to Jira and Confluence](Grant-Access-new-users)


## Legacy way - Using ID Dashboard

Until recently, we could manage our LDAP users via [ID Dashboard/Formage](Service-ID-Dashboard). We are moving away from it. In order to access formage, you need to be a member of `dashboard-administrators` LDAP group. 





