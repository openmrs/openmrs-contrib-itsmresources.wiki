# Hosts
  - AWS S3 (previously it was in bafoussaum/xsede)

# License
No license.

# Description of the services

## Static resources
Static resources, including javadoc API documentation, are hosted at [resources.openmrs.org](http://resources.openmrs.org).
<http://docs.openmrs.org> is the same server.

- [The big removal](https://talk.openmrs.org/t/can-i-delete-these-files-from-resources/10245)
- [/tools/implementationid](https://talk.openmrs.org/t/error-while-connecting-to-the-implementation-server-to-verify-implementation/11169)
- [/eclipse](https://talk.openmrs.org/t/problems-installing-eclipse-plugins/10405)
- [the migration to S3](https://talk.openmrs.org/t/docs-and-resources-migration/13758)


# How to access it
  - <http://docs.openmrs.org>
  - <http://resources.openmrs.org>

  - <http://openmrs-docs.s3-website-us-west-2.amazonaws.com/> (to skip CDN)

# Deployment
Configured via terraform, it's composed of a public S3 (object store), Cloudfront (CDN with http redirect) and ACM (for https certificates). 

Bamboo has a user configured as global variables to deploy files to this bucket. Example: <https://ci.openmrs.org/browse/DAT-DAT>

# Logs location
_s3://openmrs-docs-logs_

