It should be done in [ansible](https://github.com/openmrs/openmrs-contrib-itsmresources/tree/master/ansible)

First, find the server in <https://docs.openmrs.org/infrastructure/vms.html>. 
Go to [hostvars](https://github.com/openmrs/openmrs-contrib-itsmresources/tree/master/ansible/host_vars) and find the file _vars_ for the relevant host. 

Add the user at the top, with the following format:

```
  users:
   <openmrs_id>:
   comment: '<Full Name>'
   groups: 'admin'
   ssh_key: "<full public key>"
``` 

Create a pull request to Cintia/Burke. 

We'll merge and deploy ansible. 