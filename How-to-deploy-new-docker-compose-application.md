## Developers

  - Create a CI build or dockerhub hooks deploying the docker image to <https://hub.docker.com/u/openmrs/>. You should make sure to have a tag which will be updated on every commit or as a deployment is required. Make sure there's a proper description. 
  - Create a pull request to add the docker compose file and dependencies as a subfolder in <https://github.com/openmrs/openmrs-contrib-ansible-docker-compose/tree/master/files>. Make sure that you have a README file and healthchecks. The docker-compose file should work, and it should allow all credentials to be overridden by environment variables. Make sure to expose a port which is not already exposed on the docker host. 
  - Create a Bamboo build to execute the `sudo deploy-compose <your-compose>` (pull new images and restart compose), like <https://ci.openmrs.org/browse/DEMO-RD> . Make sure to configure the job triggers as desired (can we make it a webhook from dockerhub???? <https://blog.docker.com/2014/08/automagical-deploys-from-docker-hub/>). 

## Infra team
  - Choose a machine with docker and web groups. 
  - Get DNS name configured for it
  - {{magic happens here with credentials}}
  - Edit the host file where it's going to be deployed: <https://github.com/openmrs/openmrs-contrib-itsmresources/raw/master/ansible/host_vars/lamu.openmrs.org>
    - Add the bamboo user
    - Add the docker compose folder
    - Add nginx frontend
    - Make sure the firewall (internal and external) of the machine is allowing connections to the right port. 
  - Run ansible and profit!
