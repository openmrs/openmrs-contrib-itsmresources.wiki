Bamboo is isolated. 
It's not OpenMRS ID, and therefore you have to grant access to it from inside Bamboo.
Bamboo is very powerful. 

Just grant access to people who will be doing releases or need to run plans. 

You have to login in bamboo, and click the cog icons, Users:
https://ci.openmrs.org/admin/user/viewUsers.action

At the very end, you can add a new user.
Make sure to grant 'bamboo-admin' group, otherwise they cannot do anything

We need to be more vigilant about adding Bamboo accounts and require approvals from some other user to validate such requests at least.