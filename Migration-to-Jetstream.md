_More information on provider - [Jetstream](Provider+Jetstream)_

 - When migrating machines to Jetstream, we should attempt to make them completely automated (using ansible or docker). 
Also, we are going to attempt to create the whole infrastructure as code using terraform. 
 - Every new machine should use let's encrypt ssh certificate. 
 - It's preferable to use nginx over apache, for consistency. 
 - Complex systems with data (like atlassian suite, ID) should have a staging version (which is used to validate an upgrade). 
  - While Jetstream will be our main provider, we can choose some services and failover systems in other providers; or we will use different datacenter for the most important systems.  


## Systems with priority #1
  - **JIRA**: ID systems shouldn't share a machine with JIRA. 
  - **Maven repository redirect**: Xsede is pretty unstable. Ideally such core should be migrated/duplicated in JetStream. 
  - **ID systems*: Same as before. 

  
