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
