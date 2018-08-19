## Usage
IRC bot, SVN, Etherpad, Planet.

## Costs
No costs.

## Access

### SVN and IRC bot
We can request ssh access (with sudo) to openmrs1 machine (where the bot and SVN are running). 

In order to do that, an authorised person should send a request to <support@osuosl.org> and ask for the new user to be added to openmrs LDAP group, providing the following information:
  - Name
  - Email
  - login name
  - sshPublicKey

After successfully login to _openmrs1.osuosl.org_, you will have to override your password with `passwd`. Running `sudo -l` should yield that you have full sudo access.

The machine is controlled by Chef so, except for the Supybot configuration. _Do not modify other files or any other configuration_.

Backups for openmrs1 are present on backup3.osuosl.org and are available on request.
It is OSUOSL's responsibility to keep security patches and other administrative tasks.

### Etherpad and Planet
Those machines are with other users and we do not have any access. 

## Support

Contact OSUOSL support via e-mail - support@osuosl.org - and reference VM “openmrs1”. Support may also be available via IRC in Freenode channel #osuosl or via telephone at +1-541-737-9900.

