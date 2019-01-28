In an effort to reduce spam, we are now requiring new users to request jira/confluence access.


- Group for Confluence: `confluence-users`
- Groups for JIRA: `jira-trunk-developer` and `jira-users`.


_NOTE: do _not_ click on Groups. It will bring the application down_

To add all you need to do is update [formage](https://id.openmrs.org/panel/model/user/), our user management system for ID Dashboard.
  - Go to https://id.openmrs.org/panel/model/user  and log in (you will need to do this twice).
  - Enter the user’s OpenMRS ID into the search box
![Imgur](http://i.imgur.com/kwEFAAQ.png?1)
  - Click the “Edit” button
![Imgur](http://i.imgur.com/Tnz0xy8.png)
  - Go down to the Groups list, it is the last set of fields. Click the “Add Item”, once per group you want to add.
![Imgur](http://i.imgur.com/jUxYjO7.png)
  - Add `confluence-users`, `jira-users`, and `jira-trunk-developer`
![Imgur](http://i.imgur.com/IRGPvB2.png)
  - Finally, click the Save button located at the bottom of the page.
![Imgur](http://i.imgur.com/6KQdrZD.png)

Chances are it's going to timeout several times. Just keep retrying, it will eventually work.

The changes will be immediate if the user logs out and logs back in **Please advise users to do so**. Otherwise, it will in effect within up to 30 minutes.

Please use [formage](https://id.openmrs.org/panel/model/user/) to make these changes. It has a hook to update LDAP. See [Service-ID-Dashboard](Service-ID-Dashboard) for details. Crowd only holds a cached copy of the LDAP directory, so favor formage over it.

# Troubleshooting
If the user doesn't show up in formage, just ask them to login again to [ID](https://id.openmrs.org) from a new device or anonymous windows. If they cannot do that, if you attempt to send the reset email, it should show up in formage again. 