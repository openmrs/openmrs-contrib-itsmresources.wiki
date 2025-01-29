## Using Keycloak

We are now trialing using [Keycloak](Service-ID-Keycloak) to manage our users. 


1. Head to [Keycloak admin](https://id-new.openmrs.org/admin/) space and login with an admin user (_NOT_ OpenMRS ID)
1. In the `OpenMRS` realm, go to Users. Search for the user you'd like to reset the password. Open the desired user. 
![](images/keycloak-reset-password/01_search_user.png)
1. Go to tab `Credentials`. Select button `Credentials Reset`
![](images/keycloak-reset-password/02_credentials.png)
1. Select action `Update Password`. This will send an email to the user forcing them to change their password. 
![](images/keycloak-reset-password/03_reset_password.png)

Alternatively, in the `Credentials` tab, you can set a new password using the button `Set password`


## Legacy way - Using ID Dashboard

Go to <https://id.openmrs.org/panel/model/user> and find the user.

On the password field, you can add the new password in clear text and save. It will automatically hash and save it.