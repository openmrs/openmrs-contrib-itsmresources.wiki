## Background

[Jetstream](http://jetstream-cloud.org) is an [NSF-funded grant](https://itnews.iu.edu/articles/2014/nsf-awards-iu-6.6-million-to-build-jetstream,-a-cloud-for-science-and-engineering-research-.php) providing cloud-based computing using [OpenStack](https://www.openstack.org) that is led by [Indiana University’s Pervasive Technology Institute](https://pti.iu.edu). Cloud services are hosted at IU (Indiana University in Indianapolis, Indiana USA) and TACC (Texas Advanced Computing Center in Austin, Texas USA).

## Costs
No costs.

## Usage

OpenMRS is the benefit of a gracious donation of a Jetstream allocation from the Jetstream team. We are in the process of migrating OpenMRS services from IU XSEDE and other sites into Jetstream.

* [Terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform)
* The Jetstream web interface is used for ephemeral (short-term) services. Since we are almost exclusively using persistent servers, all interaction with Jetstream is via their API.
* Burke has created a Docker-based [CLI (command line client) tool](https://github.com/bmamlin/jetstream-api-cli) that simplifies API access and allows you to run the CLI with only Docker installed natively. There's also a separate [CLI for Jetstream2](https://github.com/bmamlin/jetstream2-api-cli).

## Access

Access requires that you have an IU XSEDE account, have been added to the OpenMRS Jetstream project through that portal (by Burke), and you have established working credentials at the TACC Portal. See below for details on these steps.

* Burke (Principal Investigator for Jetstream account)
* Cintia (cinitadr)
* Pascal (psbrandt)
* Ray Ma (omrsray)
* Ian (ibacher)

### Enrolling in Jetstream

If you have spoken with the infra team and we have agreed that you need Jetstream access, begin by signing up for an XSEDE User Portal account. In order to be granted Jetstream access (the ability to spin up VMs), you need to have one of these accounts. Browse to the [XSEDE User Portal account creation page](https://www.xsede.org/web/xup/my-xsede?p_p_id=58&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_58_struts_action=%2Flogin%2Fcreate_account), enter your information (tips for specific fields below), and submit.

* Organization: **OpenMRS**
* Department: **<ignore>**
* Degree field of study: **<ignore>**
* Position: **Other User**
* Email: **use your @openmrs.org email address**

Please let Burke know once you have an XSEDE Portal account (i.e., can successfully log in on the user login page), so he can add you to the project team.

Once your account at XSEDE has been added to the project, you will need to make another account at TACC, since TACC passwords are used for API access. Go to the [TACC Portal password reset page](https://portal.tacc.utexas.edu/password-reset/-/password/request-reset), enter your username from XSEDE, and you should get an email at your @openmrs.org address guiding you through establishing credential to the [TACC Portal](https://portal.tacc.utexas.edu/). Confirm that you can successfully log in with "TACC Credentials" (your username and the password you just configured for the TACC portal) at https://portal.tacc.utexas.edu/ before continuing.

Once you have TACC credentials, you can use Jetstream's OpenStack API. Refer to the next section of this document on API usage.

In order to provision new machines, you need to add the provision ssh key (conf/provisioning/ssh/terraform-api.key.pub) to Horizon (https://iu.jetstream-cloud.org and https://tacc.jetstream-cloud.org/, using "tacc" as the domain and your TACC credentials) with the specific name "TG-ASC170002-terraform-key" under Projects -> Compute -> Key Pairs -> Import Public Key.


## Support

The Jetstream team provides 24/7 support of cloud services. Use <https://portal.xsede.org>, identifying yourself as a member of the OpenMRS team (Project TG-ASC170002).

## Working with Jetstream resources

* Within Jetstream, **all server names should be in the form `${OS_PROJECT_NAME}-servername`** by Jetstream convention. For OpenMRS, we have used city names from Cameroon and Kenya for most of our server names.
* All OpenStack **commands work against _either_ IU or TACC, depending on which API is selected**. Burke's CLI tool provides convenient aliases, so you can switch between APIs by simply typing `iu` or `tacc` at the command line. When you issue API commands, you will only see and affect resources within that site.

### Terraform
To create permanent machines, follow instructions in <https://github.com/openmrs/openmrs-contrib-itsm-terraform>

### CLI
Follow [Provider Jetstream - CLI](Provider-Jetstream---CLI)

### Jetstream API
Follow [Provider Jetstream - API](Provider-Jetstream---API)

### VM Sizes
Sizes from the [Jetstream wiki](https://iujetstream.atlassian.net/wiki/x/G4AKAQ):

Name    | CPUs |  RAM   |  Disk
------- | ---- | ------ | ------
Tiny    |   1  |   2 GB |   8 GB
Small   |   2  |   4 GB |  20 GB
Medium  |   6  |  16 GB |  60 GB
Large   |  10  |  30 GB | 120 GB
XLarge  |  24  |  60 GB | 240 GB
XXLarge |  44  | 120 GB | 480 GB

When creating new servers, default to Small size unless there are specific requirements for a different size.


SUSPENDED instances will be charged 0.75 SUs per vCPU_core-hour (75%).
STOPPED instances will be charged 0.50 SUs per vCPU_core-hour (50%).
SHELVED isntances will not consume SUs as a shelved instance is removed from the hypervisor and placed into storage, freeing the resource for other users.


## Resources

* [Jetstream Wiki](https://iujetstream.atlassian.net/wiki/display/JWT/Jetstream+Public+Wiki)
* [OpenStack](https://www.openstack.org)-based environment for managing virtual machines and cloud resources.
* <http://wiki.jetstream-cloud.org/XSEDE+Service+Units+and+Jetstream>
* <http://wiki.jetstream-cloud.org/Jetstream+Allocations>
* <http://wiki.jetstream-cloud.org/Instance+management+actions>