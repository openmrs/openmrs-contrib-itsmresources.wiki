# Location

  - Production: menji/Jetstream

# License
Free license renewed every year.

# Description of the service
Wiki pages.

# How to access it
  - <https://wiki.openmrs.org>


# How to restart it
service confluence restart

# Logs location

```
/data/confluence_home/logs/atlassian*.log
/opt/confluence/logs/*
```

# Backup restoring
  - Home folder: 
      - download latest tar file from S3
      - restore to `/data/confluence_home`
  - Mysql database
      - download latest tar file from S3
      - Use restore as described in <https://github.com/openmrs/openmrs-contrib-docker-cron-backup>
