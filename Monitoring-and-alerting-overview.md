Our main internal monitoring is based on [Datadog](Cloud-Services-Monitoring). This will have all the details when machines are down, running out of disk, memory or CPU. It will be sent by infrastructure email. 

[Pingdom](Cloud-Services-Alerting) have HTTP checks on public services. Pingdom will also create tickets in helpdesk. 

We do have accounts in pageduty, which will alert whoever is on-call. Pageduty can be triggered by critical tickets on helpdesk, pingdom alerts. 

We also have a [dashboard](Cloud-Services-Status) with the status of our infrastructure, with data coming from pingdom. 
