_Note: Jetstream migration guidelines in [here](Migration-to-Jetstream)_

## Terraform
  - Use [terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform) to provision new machine. 
    - `./build create <machine>` to start new terraform stack. 
    - Review `variables.tf` file. 
      - Make sure `update_os` and `use_ansible` to false to start with. 
      - Change variable _has_backup_ to true if the machine should have backups, and uncomment `outputs.tf`. Check [Backups Strategy](Backups-Strategy) for details.
      - Check the DNS aliases. Each application/port publicly accessible should be using a different DNS record, as we aim to only use port 443 for all our web applications.
      - Run terraform using `./build plan <machine>` and `./build apply <machine>`
      - Wait for the machine to complete the initial apt update. Modify terraform variable `update_os` to true, and apply terraform again to update packages. 
      - Update documentation:
        - `./build docs`
        - `./build plan docs && ./build apply docs`

At this point, machine will be only accessible using root/[terraform private key](https://github.com/openmrs/openmrs-contrib-itsm-terraform/tree/master/conf/provisioning/ssh)
   
## Ansible (first run)
  - Add machine to relevant inventory file and create host var files in [ansible](https://github.com/openmrs/openmrs-contrib-itsmresources/tree/master/ansible).
  - If the machine should have a docker apps, follow [this guide](https://github.com/openmrs/openmrs-contrib-itsmresources/wiki/How-to-deploy-new-docker-compose-application) to check all requirements
  - Verify that datadog tags have the correct values.
  - If the machine should have backups, add to _backups_ group and add outputs from terraform as _aws_ variables in host_var file.
  - Secrets should go to `vault` file, and should be encrypted using `ansible-vault`
  - Commit and push changes to github
  - Modify terraform variable `use_ansible` to true, and run `./build plan <machine>` and `./build apply <machine>`. For some reason, the first runs can fail on datadog. 

## Monitoring
- Verify alerts in datadog
- Add monitoring in pingdom and status.io (only if production)
- Add machine to [Server inventory](Server-Inventory) and add its service to this wiki