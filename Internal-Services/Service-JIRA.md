# Location

  - Production: melong/Jetstream

# License
Free license renewed every year.

# Description of the service
Issue tracker

# How to access it
  - <https://tickets.openmrs.org>
  - <https://issues.openmrs.org>


# How to restart it
service jira restart

# Logs location

```
/data/jira_home/log/atlassian-jira.log
```

# Backup restoring
  - Home folder: 
      - download latest tar file from S3
      - restore to `/data/jira_home`
  - Mysql database
      - download latest tar file from S3
      - Use restore as described in <https://github.com/openmrs/openmrs-contrib-docker-cron-backup>
