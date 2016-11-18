## Usage
Still not in use. Soon to host Confluence and JIRA.

  - OpenStack based environment for managing vm’s and cloud resources.
  - Good for both “full time” (server) and transient/ephemeral type (dev testing) use cases.
  - Slated to supplement and/or replace our XSEDE infrastructure. Launching March 2016.
  - Led by Indiana University Pervasive Technology Institute (IU-PTI)
  - <http://jetstream-cloud.org/>
  - We don't use the Jetstream UI. For persistent servers, we use their API. <https://github.com/bmamlin/jetstream-api-cli>


## Access

## Creating resources
As far as we know, the Jetstream service are hosted using openstack. Having VM’s in here is a little different than than other services and more similar to AWS. For example, managing servers and security it's completely done in the Tenant GUI. In this GUI is where you will create a VM, choose the resources(CPU RAM and local storage) and the security Policy( ports). The security group is where you add the ports and the CDR. Usually doing port 80 and CDR 0.0.0.0/24 is fine but, not sure in this project. Using Openstack makes it that using ufw or iptables is no longer necessary. You can open all the ports you want in the OS but, it's not going to matter if they are not open on the GUI.

We will need to learn to use openstack, if it is the cloud application. Another tool to manage VM creating and ports, it's using supernova. Supernova allows you to do everything over the CL and manage everything you can do in the GUI.

### Support
