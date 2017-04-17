_More information on provider - [Jetstream](Provider+Jetstream)_

 - When migrating machines to Jetstream, we should attempt to make them completely automated (using ansible or docker). 
Also, we are going to attempt to create the whole infrastructure as code using terraform. 
 - Every new machine should use let's encrypt ssh certificate. 
 - It's preferable to use nginx over apache, for consistency. 



JIRA: ID systems shouldn't share a machine with JIRA