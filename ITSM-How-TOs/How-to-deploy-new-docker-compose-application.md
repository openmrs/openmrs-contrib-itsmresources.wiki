## For Developers
  - Follow <https://github.com/openmrs/openmrs-contrib-ansible-docker-compose>

## For Infra team

### Docker compose Ansible role
  - Review, approve and merge pull request
  - Using ansible vault, create a `.env` file overriding every necessary credentials. Use randomly generated strings with at least 30 chars. `ansible-vault encrypt .env` (vault shared passphrase in in lastpass, also encrypted with git-crypt in main ansible repository).
  - After choosing the host to deploy, verify there's no other service on the port exposed by the docker-compose app. If so, change it to some other port. 

### Terraform
  - If desired DNS or the docker host don't exist already, create it using [terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform). Details in [Provision-new-machine](Provision-new-machine). 

### Ansible main tree
   - Edit ansible host_var files:
      - add to `docker_deployment` array
      - add to `docker_deployable_images` (if using docker autodeploy)
      - add DNS to `letsencrypt_cert_domains` 
      - add new server to nginx configuration (redirect on 80, service on 443 and acme-challenge location for letsencrypt). 
      - If deploying images will happen Bamboo build (ssh, synchronous), make sure `bamboo` user can ssh into the host. 

   - Make sure inventory should have `docker`, `web`, and `web-tls`. If 

### CI/Deployment
  - Automatic deployment of new images can be done in two different ways:
    - Create a Bamboo build to execute the `sudo deploy-compose <your-compose>`, like <https://ci.openmrs.org/browse/DEMO-RD> . 
    - Configure autodeploy using a webhook in Dockerhub, like <https://hub.docker.com/r/openmrs/openmrs-reference-application-distro/~/settings/webhooks/>. The last part of the string will be the token, which can be retrieved in `/root/docker/dockerhub-webhook/.env` on the destination machine. 
   - To restart it (as a one-off) you can use `deploy-compose <your-compose>` whenever desired. 

### Monitoring
  - Add the servers to pingdom

Missing:
  - Volumes backups