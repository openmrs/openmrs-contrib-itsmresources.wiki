 - New machines should be created in [Jetstream](Provider+Jetstream), fully automated. 
   - Terraform
   - Ansible/Puppet
   - Docker
 - Do not use user docker for JIRA, Confluence, Crowd or Bamboo. They will also have their own mysql database, isolated. 
 - Every new machine should use let's encrypt ssh certificate.
 - It's preferable to use nginx over apache, for consistency.
 - Complex systems with data (like atlassian suite, ID) should have a staging version (which is used to validate an upgrade) - or at least a quick way to regenerate one. 
  - Systems with state on the filesystem should do it in a different volume. 
  - Backup files should be generated daily. Check [Backups strategy](Backups-Strategy)
  - Check [Monitoring and alerting overview](Monitoring-and-alerting-overview) as well. 

  - While Jetstream will be our main provider, we can choose some services and failover systems in other providers; or we will use different datacenter for the most important systems. 

