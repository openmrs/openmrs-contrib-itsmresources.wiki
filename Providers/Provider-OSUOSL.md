## Usage
IRC bot, SVN, Etherpad, Planet.

## Costs
No costs.

## Access
We can request ssh access (with limited sudo) to openmrs machine (where the bots and SVN is running). 
In order to do that, an authorised person should send a request to <support@osuosl.org> and ask for the new user to be added to openmrs LDAP group, providing the following information:
  - Name
  - Email
  - uid (login name)
  - sshPublicKey

After successfully login to _openmrs1.osuosl.org_, running `sudo -l` should yield that you have access to certain supybot commands.

The machine is controlled by Chef so, except for the Supybot configuration

Backups for openmrs are present on backup3.osuosl.org and are available on request.
It is OSL's responsibility to upgrade openmrs and other administrative tasks.

## Support

System Uptime & Status: https://munin.osuosl.org/osuosl.org/openmrs.osuosl.org/index.html
Contacts
Contact OSUOSL support via e-mail - support@osuosl.org - and reference VM “openmrs1”. Support may also be available via IRC in Freenode channel #osuosl or via telephone at +1-541-737-9900.


Etherpad and planet are in a different machine shared with other users.
