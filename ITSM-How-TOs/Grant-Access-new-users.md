
In an effort to reduce spam, we are now requiring new users to request jira/confluence access.

- Group for Confluence: `confluence-users`
- Groups for JIRA: `jira-trunk-developer` and `jira-users`.


First, ensure you have access to a user that can [manage user permissions](Grant-User-Management-Admin). 


### Keycloak

1. Head to [Keycloak admin](https://id-new.openmrs.org/admin/) space and login with an user management admin user (_NOT_ OpenMRS ID)
2. Change to the In the `OpenMRS` realm
![](images/keycloak-add-role/01_login.png)
1. In the `OpenMRS` realm, go to Users. Add the username desired, and search for it
![](images/keycloak-add-role/02_select_users.png)
1. Open the user, and head to groups
![](images/keycloak-add-role/03_groups.png)
1. Search for the group desired (e.g.  `jira-trunk-developer` and `jira-users`, `confluence-users`) and join it
![](images/keycloak-add-role/04_joing.png)


