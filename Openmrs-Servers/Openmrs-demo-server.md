# Location
  - Staging: none
  - Production: lamu/Jetstream

_Note: This service used to be in bafoussam, manually setup (you can still access it using <demo-old.openmrs.org>). Now it's completely in ansible and dockerised._
<https://talk.openmrs.org/t/finally-demo-server-is-stable/10000>


# How to access it
  - <http://demo.openmrs.org>

# Builds
  - <https://ci.openmrs.org/browse/DEMO-RD> - reset docker containers
  - <https://ci.openmrs.org/deploy/viewEnvironment.action?id=87162882> - deploy 'demo' tag to <https://hub.docker.com/r/openmrs/openmrs-reference-application-distro/> 

# Restarting service
`sudo deploy-compose demo`

When a new image is deployed, the server should be automatically deployed using the autodeploy and dockerhub webhook. The autodeploy logs will be in `/root/docker/demo/deploy.log`

