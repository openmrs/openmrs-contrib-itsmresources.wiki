Backups should be kept in S3 (bucket openmrs-backups). S3 is configured to
archive to Glacier after 30 days, and delete after 6 months
(deleting before 3 months is actually more expensive).

Each server will have a separate access key pair, which only allows writes
into a specific folder of the S3 bucket.
All AWS resources are being created by cloudformation
(i.e., nothing is done manually on AWS console). Stack can be seen on [AWS console](https://us-west-2.console.aws.amazon.com/cloudformation/home?region=us-west-2]).
The credentials per machine are on the output of that stack.

So, on each server, there should be:
A cron task or equivalent which will get all relevant files into _/opt/backups_
AWS credentials for that server
Python and aws-cli installed
Cron task to upload all files in _/opt/backups_ to _s3://openmrs-backups/<hostname>/<yyyy-mm-dd>/_ and delete them on disk on completion.


Exception is talk/discourse. Discourse is configured to upload its backups straight to S3, bucket openmrs-talk-backups.

For all manually uploaded backups, use S3 bucket _openmrs-manual-backup_.
