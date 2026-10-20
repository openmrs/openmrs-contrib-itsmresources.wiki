## License

MPL 2.0

# <img src="images/trustbot-icon.svg" height="25" /> OpenMRS Trustbot

## Description of the service

OpenMRS Trustbot is a simple service that helps automate and simplify aspects of 
trust within the OpenMRS community. It's most useful feature is providing an API 
for granting or revoking Keycloak group members allowing access to OpenMRS community 
resources (wiki and JIRA).

Workflows in Discourse (OpenMRS Talk) are configured to POST to a `trustbot` endpoint 
whenever a user raises to or falls below Trust Level 2 in Discourse. Rules in `trustbot` 
are configured to add or remove appropriate Keycloak groups.

Trust slash commands are available within a private channel in Slack, allowing 
selected community members to grant or revoke trust with a simple command.

There is a GitHub action on the trustbot repo configured to deploy any tagged 
versions (tags with "vX.Y.Z" pattern) to Docker Hub as `openmrsinfra/trustbot`.

For more details, refer to the [trustbot repository](https://github.com/openmrs/openmrs-contrib-trustbot).

## Source

[openmrs-contrib-trustbot](https://github.com/openmrs/openmrs-contrib-trustbot)