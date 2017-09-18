## Developers
  - Follow <https://github.com/openmrs/openmrs-contrib-ansible-docker-compose>

## Infra team

  - Approve and merge pull request
  - Using ansible vault, create a `.env` file overriding every necessary credentials. Use randomly generated strings with at least 30 chars. `ansible-vault encrypt .env` (vault shared passphrase in in lastpass, also encrypted with git-crypt in main ansible repository).

  - If desired DNS doesn't exist, create it using 


    - Edit `host_vars`; add the new docker-compose to `docker_deployment` array, `docker_deployable_images` (if using docker autodeploy), letsencrypt_cert_domains new DNS name and nginx configuration (redirect on 80, service on 443 and acme-challenge location for letsencrypt). 
    - Verify there's no other service on the port exposed by the docker-compose app. If so, change it to something else. 
    - It should have `docker`, `web` groups available.  
    - Make sure the firewall (internal and external) of the machine is allowing connections to 80 and 443.
    - If deploying images via Bamboo build, make sure to add the 'bamboo' user
    - If deploying using docker autodeploy, configure `docker_deployable_images`. It will allow docker-webhook compose to be installed and run.  

  - Configure a CNAME DNS name in our DNS provider. 

  - On the [host_vars file](https://github.com/openmrs/openmrs-contrib-itsmresources/raw/master/ansible/host_vars/lamu.openmrs.org):
    - Add the docker compose folder name
    - Add nginx proxy configuration. 
  - If you are adding a new DNS to an existing machine, make sure to run delete-certs.yml playbook, to delete old certificate. 
  - Run ansible (site.yml playbook) and profit!


  - Automatic deployment of new images can be done in two different ways:
    - Create a Bamboo build to execute the `sudo deploy-compose <your-compose>`, like <https://ci.openmrs.org/browse/DEMO-RD> . 
    - Configure autodeploy using a webhook in Dockerhub, like <https://hub.docker.com/r/openmrs/openmrs-reference-application-distro/~/settings/webhooks/>. The last part of the string will be the token, which can be retrieved in `/root/docker/dockerhub-webhook/.env` on the destination machine. 
   - To restart it (as a one-off) you can use `deploy-compose <your-compose>` whenever desired. 


  - Add the servers to pingdom

Missing:
  - Volumes backups