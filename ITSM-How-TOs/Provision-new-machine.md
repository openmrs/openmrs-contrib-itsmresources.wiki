_Note: Jetstream migration guidelines in [here](Migration-to-Jetstream)_

## Terraform
  - Use [terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform) to provision new machine and run ansible. Use `./build create <machine>` to start new terraform stack. Review `variables.tf` file.  Use `./build plan <machine>` to check changes and `./build apply <machine>` to create the machine and its resources. 
    - If the machine should have backups, change variable _has_backup_ to true and uncomment `outputs.tf`. Check [Backups Strategy](Backups-Strategy) for details. 
    - Create a terraform resource 'dme_record' for each DNS record it'll be using. Each application/port publicly accessible should be using a different DNS record, as we aim to only use port 443 for all our web applications. 
    - Modify terraform variable `update_os` to true, and apply terraform again to update packages. Note: sometimes this step fails due to some other process running. Just wait for the apt process to finish on that case. 

At this point, machine will be only accessible using root/[terraform private key](https://github.com/openmrs/openmrs-contrib-itsm-terraform/tree/master/conf/provisioning/ssh)
    
## Ansible (first run)
  - Add machine to relevant inventory file and create host var files in [ansible](https://github.com/openmrs/openmrs-contrib-itsmresources/tree/master/ansible). 
  - If the machine should have a docker apps, follow [this guide](https://github.com/openmrs/openmrs-contrib-itsmresources/wiki/How-to-deploy-new-docker-compose-application) to check all requirements
  - Verify that datadog tags have the correct values. 
  - If the machine should have backups, add to _backups_ group and add outputs from terraform as _aws_ variables in host_var file. 
  - Secrets should go to `vault` file, and should be encrypted using `ansible-vault`
  - Commit and push changes to github
  - Modify terraform variable `use_ansible` to true, and run `./build plan <machine>` and `./build apply <machine>`

## Monitoring
- Verify alerts in datadog
- Add monitoring in pingdom and status.io (only if production)
- Add machine to [Server inventory](Server-Inventory) and add its service to this wiki