# Hosted by
<https://slack.com/>

# Description of the service
Slack community for OpenMRS at https://openmrs.slack.com/

# How to access it
Owners include Jan Flowers, Paul Biondich, Burke Mamlin, Grace Potma, Erica Kigotho

Admins include Beryl, Cintia, Ian, Jayasanka, Dimitri, and Veronica.

Slack is a publicly available service for community chats. Billing is handled by OpenMRS, Inc. through the _accounting@_ email address.

# Self Sign-up
Self signup is managed through a Google Form-based trick, where the 
user enters their email address into a Google Form and submitting the 
form automatically triggers a signup using an _infrastructure@_ Slack
account called _OpenMRS Inviter_ (in Slack). See the 
[openmrs-contrib-slackform](https://github.com/openmrs/openmrs-contrib-slackform) repository for details.

# Troubleshooting

If invite emails are being sent, it's possible the **OpenMRS Inviter** Slack user acccount
might be having an issue. First, fetch the legacy API token being used by 
opening the "Slack Signups" Google Sheet in the infrastructure shared Google Drive 
and using the menu Extension > Apps Script to open the script editor with the `Code.gs` 
script. At the top of that script, you'll find the legacy token.

Verify the legacy token with this:
```bash
curl -sS \
  -H 'Authorization: Bearer TOKEN' \
  'https://slack.com/api/auth.test'
```

If that provides some information about the slack user, then you can simulate an email 
request with:
```bash
curl -X GET \
  'https://openmrs.slack.com/api/users.admin.invite?email=username%40example.com&token=TOKEN'
```
_(replacing `username%40example.com` with the target email address using `%40` instead of `@`)_

If you get something like this:
```json
{"ok":false,"error":"inviter_email_not_verified"}
```
it means the email for the OpenMRS Inviter account needs to be re-verified. You can find 
the **slack.com (OpenMRS Inviter)** credentials in 1Password. Use them to authenticate as 
OpenMRS Inviter in an incognito window. Then navigate to [https://openmrs.slack.com/account/settings](https://openmrs.slack.com/account/settings) 
and change the email temporarily to one you control. Copy the link to confirm and open it in 
a tab of your incognito window. Then repeat the process using the `infrastructure` email address 
You'll obviously need access to `infrastructure@o.o` emails to confirm the change back. Once the 
infra email has been confirmed, Slack invites should work again.
