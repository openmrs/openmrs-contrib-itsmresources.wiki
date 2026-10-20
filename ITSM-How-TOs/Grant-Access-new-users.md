> [!NOTE]
> <img src="images/trustbot-icon.svg" height="25" /> trustbot automatically grants access to new users 
> when they reach trust level 2 ("member" level) within OpenMRS Talk. This can happen automatically after 
> a user spends a few days reading OpenMRS Talk posts, introducing themselves, and interacting with the 
> community on OpenMRS Talk. So, **in most cases access no longer needs to be granted manually**.

In an effort to reduce spam, community members are not instantly granted access to JIRA (issues) and 
Confluence (our wiki) just for signing up for an OpenMRS ID.

Thanks to [`trustbot`](Services-Trustbot), most users will automatically be granted access after 
spending some time interacting with the community on OpenMRS Talk.

For those who need accelerated access to JIRA/Confluence and can't wait for trust to be earned, 
access can be granted easily through Slack. Community members with privileged access to the 
`trustbot` private channel in Slack can issue the command:

```
/trust <openmrs id>
```

within the private `trustbot` OpenMRS Slack channel to grant JIRA/Confluence access to the 
provided OpenMRS ID.

## Legacy Keycloak approach

> [!WARNING]
> We should no longer need to access Keycloak directly to grant access to JIRA/Confluence. Most 
> users will get access granted automatically after spending some time interacting with the community 
> on OpenMRS Talk. For those who need accelerated access, members with access to the private 
> `trustbot` OpenMRS Slack channel can issue a simple `/trust` command to grant access without 
> needing to go to Keycloak. The text below is retained for historic purposes only.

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


