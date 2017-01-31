## Developers
  - Follow <https://github.com/openmrs/openmrs-contrib-ansible-docker-compose>

## Infra team

  - Approve and merge pull request
  - Using ansible vault, create a `.env` file overriding every necessary credentials. Use randomly generated strings with at least 30 chars. 


  - Deployment of new images can be done in two different ways:
    - Create a Bamboo build to execute the `sudo deploy-compose <your-compose>`, like <https://ci.openmrs.org/browse/DEMO-RD> . 
    - Configure a webhook in Dockerhub. 


  - Choose a machine with docker and web groups. 
    - Make sure the firewall (internal and external) of the machine is allowing connections to 80 and 443.
  - Get DNS name configured for it
  - Edit the [host file](https://github.com/openmrs/openmrs-contrib-itsmresources/raw/master/ansible/host_vars/lamu.openmrs.org) where it's going to be deployed:
    - Add the bamboo user
    - Add the docker compose folder name
    - Add nginx proxy configuration
  - Run ansible and profit!
