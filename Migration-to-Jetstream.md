_More information on provider - [Jetstream](Provider+Jetstream)_

 - When migrating machines to Jetstream, we should make them completely automated (using ansible and/or docker). 
Also, we are going to attempt to create the whole infrastructure as code using terraform. 
 - Every new machine should use let's encrypt ssh certificate. 
 - It's preferable to use nginx over apache, for consistency. 
 - Complex systems with data (like atlassian suite, ID) should have a staging version (which is used to validate an upgrade) - or at least a quick way to regenerate one. 
  - Systems with state on the filesystem (e.g. JIRA, Confluence, Bamboo) should do it in a different volume. Also, backup files should be generated daily.  
  - We should have mysql instance, with replication, protected by firewall. 

  - While Jetstream will be our main provider, we can choose some services and failover systems in other providers; or we will use different datacenter for the most important systems.  
  - We have machines in 4 different other providers; XSEDE is the most unstable one we have and OSUOSL has a pretty bad support, while we are paying DO and MediaTemple.
  - Jetstream doesn't have any kind of backup, so we should take care of it carefully. Try to not mix applications which keep state with stateless/disposable applications. 

## Systems with priority #1
  - **JIRA**: ID systems shouldn't share a machine with JIRA. 
  - **Wiki**
  - **Maven repository redirect**: Xsede is pretty unstable. Ideally such core should be migrated/duplicated in JetStream. 
  - **ID systems**: Same as before. 

## Systems with priority #2
  - **CI and agents**
  - **Sonar**
  - **Talk**
  - **Chat bots**: from ndu and meetbot

## Other systems to be migrated
  - **Atlas**
  - **Static resources**
  - **om.rs**
  - **Wordpress blogs**: main site and blogs.openmrs.org
  - **Platform test environments**

## Systems to deprecate maybe?
  - SVN
  - notes should be migrated? 


