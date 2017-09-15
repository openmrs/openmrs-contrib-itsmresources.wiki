_Note: Jetstream migration guidelines in [here](Migration-to-Jetstream)_

- Add machine to inventory and create var files in [ansible](https://github.com/openmrs/openmrs-contrib-itsmresources/tree/master/ansible). If the machine should have a docker app, follow [this guide](https://github.com/openmrs/openmrs-contrib-itsmresources/wiki/How-to-deploy-new-docker-compose-application)
- Use [terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform) to provision new machine and run ansible. Use `./build create <machine>` to start new terraform stack
- If the machine should have backups, check [Backups-Strategy](Backups-Strategy)
- Verify alerts in datadog
- Add monitoring in pingdom and status.io (if production)
- Add machine to [Server inventory](Server Inventory) and add its service to this wiki