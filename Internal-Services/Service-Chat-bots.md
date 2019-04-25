_Check [Cloud-Service-Chat-bots](Cloud-Service-Chat-bots) for our Cloud Chat Bots_

_Check <https://wiki.openmrs.org/x/vAMjAw> for more details on bots_


# Supybot IRC Bot
User: @OpenMRSBot

The IRC bot runs on OSUOSL infrastructure. 
We have sudo access, and we can edit and restart this bot. 


This bot does a lot of things, including parsing some RSS into IRC. 

To edit its configuration:
```
sudo vi /data/openmrs/supybot/OpenMRSBot.conf
sudo systemctl reload limnoria
sudo systemctl restart limnoria
```
Note that this machine is mostly maintained by Chef. 
[ITSM-4143](https://issues.openmrs.org/browse/ITSM-4143) to move to Jetstream. 

Some [generated docs](https://github.com/isears/openmrs-contrib-ansible-docker-compose/blob/4f9fe823e13a38677a38367fc6d5542c937875cc/files/irc-bot/README.md) and [conf
](https://github.com/isears/openmrs-contrib-ansible-docker-compose/blob/4f9fe823e13a38677a38367fc6d5542c937875cc/files/irc-bot/OpenMRSBot.conf)

# Telegram Bot
User: @TelegramBot9

The Telegram bot runs on Digital Ocean (ndu). 
It replicates the messages in IRC to Telegram. 

The steps taken to create and configure this bot are in /root/README. From these instructions:

```
# cd /opt
# git clone https://github.com/FruitieX/teleirc
# cd teleirc
# docker build -t openmrs/teleirc extras
# docker run --name=teleirc-data \
    -v /var/teleirc:/home/teleirc/.teleirc \
    openmrs/teleirc echo 'data teleirc'
# docker run --rm --volumes-from=teleirc-data openmrs/teleirc teleirc --genconfig
# docker run --name=teleirc -p 9090:9090 \
    -d --restart=always --volumes-from=teleirc-data openmrs/teleirc
```

Configuration available in `/var/teleirc`. If adding or renaming a channel, you might have to change configuration and follow instructions on the docker logs. 

To restart if it stopped:
```
$ ssh ndu.openmrs.org
$ sudo su root -
# docker start teleirc
```

# Scrum Bot
User: @omrs-scrum-bot

  - This is a digitalocean box of Darius’s, and he has credentials). Pascal should have credentials too. 
  - occasionally this bot crashes and needs to be restarted (we haven’t debugged why, or prioritized this)
  - to (re)start: ssh root@104.131.56.36 and then ./update-web.sh
  - there are some discussions to move it to jetstream


```
[21:24] == omrs-scrum-bot [~nodebot@104.131.56.36]
[21:24] ==  realname : nodeJS IRC client
[21:24] ==  channels : #openmrs
[21:24] ==  server   : orwell.freenode.net [Amsterdam, NL, EU]
[21:24] == End of WHOIS
[21:24] == omrs-scrum-bot [~nodebot@104.131.56.36]
[21:24] ==  realname : nodeJS IRC client
[21:24] ==  channels : #openmrs
[21:24] ==  server   : orwell.freenode.net [Amsterdam, NL, EU]
[21:24] == End of WHOIS
```

<https://github.com/djazayeri/openmrs-contrib-scrumbot>

