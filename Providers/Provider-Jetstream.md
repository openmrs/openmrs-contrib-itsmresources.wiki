## Background

[Jetstream](http://jetstream-cloud.org) is an [NSF-funded grant](https://itnews.iu.edu/articles/2014/nsf-awards-iu-6.6-million-to-build-jetstream,-a-cloud-for-science-and-engineering-research-.php) providing cloud-based computing using [OpenStack](https://www.openstack.org) that is led by [Indiana University’s Pervasive Technology Institute](https://pti.iu.edu). Cloud services are hosted at IU (Indiana University in Indianapolis, Indiana USA) and TACC (Texas Advanced Computing Center in Austin, Texas USA).

## Costs
No costs.

## Usage

OpenMRS is the benefit of a gracious donation of a Jetstream allocation from the Jetstream team. We are in the process of migrating OpenMRS services from IU XSEDE and other sites into Jetstream.

* [OpenStack](https://www.openstack.org)-based environment for managing virtual machines and cloud resources.
* [Terraform](https://github.com/openmrs/openmrs-contrib-itsm-terraform)
* The Jetstream web interface is used for ephemeral (short-term) services. Since we are almost exclusively using persistent servers, all interaction with Jetstream is via their API.
* Burke has created a Docker-based [CLI (command line client) tool](https://github.com/bmamlin/jetstream-api-cli) that simplifies API access and allows you to run the CLI with only Docker installed natively.

## Access

Access requires that you have an IU XSEDE account, have been added to the OpenMRS Jetstream project through that portal (by Burke), and you have established working credentials at the TACC Portal. See below for details on these steps.

* Burke (Principal Investigator for Jetstream account)
* Pascal
* Cintia
* Mayank
* Cha'gara
* Ryan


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


## Support

The Jetstream team provides 24/7 support of cloud services. E-mail help@xsede.org with any issues, identifying yourself as a member of the OpenMRS team (Project TG-ASC160035).

## Working with Jetstream resources

### Terraform
Follow instructions in <https://github.com/openmrs/openmrs-contrib-itsm-terraform>

### CLI
The following assume you have the CLI client properly configured and you have installed your public key under your username.

#### Listing Servers

```bash
$ iu ;# type "iu" or "tacc" first to specify the site to use
$ nova list
```

#### Creating a New Server

```bash
$ iu ;# type "iu" or "tacc" first to specify which site to use
$ nova boot ${OS_PROJECT_NAME}-servername \
    --flavor m1.small \
    --image 87e08a17-eae2-4ce4-9051-c561d9a54bde \
    --key-name your-username \
    --security-groups global-ssh \
    --nic net-name=${OS_PROJECT_NAME}-openmrs-net
```

#### Assigning an IP address

```bash
$ nova floating-ip-create public
$ nova floating-ip-associate ${OS_PROJECT_NAME}-servername your.ip.number.here
```

#### Opening HTTP access

All ports are blocked by default in Jetstream. The `global-ssh` secgroup opens port 22 and is included in the server creation command above. In order for the server to be accessible on the web (ports 80 and 443), you must add secgroup `global-web` to the new server.

```bash
$ nova add-secgroup ${OS_PROJECT_NAME}-severname global-web
```

#### Server management

```bash
$ nova reboot ${OS_PROJECT_NAME}-servername
$ nova suspend ${OS_PROJECT_NAME}-servername
$ nova stop ${OS_PROJECT_NAME}-servername
```

#### Delete a server

> Use this delete command with extreme caution. There is no
> confirmation and it is not reversible! Once you hit the
> enter key, the server will be gone for good.

```bash
$ nova delete ${OS_PROJECT_NAME}-servername
```


### Jetstream API

#### Getting Started

While you're free to set up an OpenStack client natively, Burke has created a Docker-based tool that allows you to skip that step. Start by confirming that recent versions of git, docker, and docker-compose are installed on your machine:

```bash
$ git --version && docker --version && docker-compose --version
git version 2.9.3 (Apple Git-75)
Docker version 1.12.3, build 6b644ec
docker-compose version 1.8.1, build 878cff1
```

If you don't have git installed on your machine, you probably shouldn't be reading this document. :wink: If you don't have docker or docker-compose installed, go to [Docker.com](https://www.docker.com) and follow the install instructions for your OS to get both installed and working in your environment. Then you can clone Burke's Jetstream API CLI tool and run it:

```bash
$ git clone https://github.com/bmamlin/jetstream-api-cli.git
$ cd jetstream-api-cli
$ cp jetstream.env.sample jetstream.env ;# edit jetstream.env settings
$ ./cli.sh
```

Before you can successfully use the API, you will need to configure
the settings in a `jetstream.env` file. The parts you will need to
provide are:

* project-name = **TG-ASC160035**
* username = your TACC portal username (probably same as XSEDE portal)
* password = your TACC portal password (NOT your XSEDE password)
* auth-url for IU = you'll need to get this from someone on the infra team who already has access
* auth-url for TACC = you'll need to get this from someone on the infra team who already has access
* default-auth-url = set this to the auth-url for IU

> The Jetstream team has asked that the Auth URLs for the Jetstream
> APIs not be shared publicly, so they should not be posted in public
> chats (IRC or Telegram) or put into any website contact out of
> respect for their request. Sharing amongst our team is no problem.
> You can get these API urls from anyone on the infra team who has
> them.

If you have the APIs properly configured, you can confirm it by listing the servers at each site:

```bash
$ iu
OpenStack pointing to IU
$ nova list
+-----------------------...
| List of servers at IU ...
+-----------------------...

$ tacc
OpenStack pointing to TACC
$ nova list
+-------------------------...
| List of servers at TACC ...
+-------------------------...
```

If you get errors instead of a list of servers, then you probably don't have your `jetstream.env` settings configured properly.

#### Using the OpenStack API

Most of this comes from the Jetstream Wiki's [OpenStack command line](https://iujetstream.atlassian.net/wiki/x/AgAkAg) page. Here are some general tidbits you should know when using the API:

* In Jetstream, **all server ports are closed by default**. While our ansible scripts may run [UFW](https://wiki.ubuntu.com/UncomplicatedFirewall), it's redundant in Jetstream, since only ports specifically opened via the Jetstream API will be publicly accessible.
* Within Jetstream, **all server names should be in the form `${OS_PROJECT_NAME}-servername`** by Jetstream convention. For OpenMRS, we have used city names from Cameroon and Kenya for most of our server names.
* All OpenStack **commands work against _either_ IU or TACC, depending on which API is selected**. Burke's CLI tool provides convenient aliases, so you can switch between APIs by simply typing `iu` or `tacc` at the command line. When you issue API commands, you will only see and affect resources within that site.

> Burke has already created security groups, networks, subnets,
> and routers at both IU and TACC for OpenMRS.

##### Adding your Public Key

The easiest way to add your public key is to start up the CLI manually (instead of the cli.sh script) to add a volume to your public key so you can reference it directly. This only needs to be done once. Assuming you've already run the CLI tool and it created a docker image (seen via `docker images` command) named `jetstreamapicli_cli` and your public key is in `~/.ssh/id_rsa.pub` on your local machine, then you could do this:

```bash
$ docker run --rm -it -v ~/.ssh:/root/.ssh:ro jetstreamapicli_cli bash
$ nova keypair-add --pub-key /root/.ssh/id_rsa.pub your-username
```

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

## Resources

* [Jetstream Wiki](https://iujetstream.atlassian.net/wiki/display/JWT/Jetstream+Public+Wiki)
