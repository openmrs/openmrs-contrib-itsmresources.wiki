# License
No license.



# Supybot IRC Bot
User: @OpenMRSBot

The IRC bot runs on OSUOSL infrastructure. 
We have limited sudoers access, and we can edit and restart this bot. 
<https://wiki.openmrs.org/x/vAMjAw>

This bot does a lot of things, including parsing some RSS into IRC. 

To edit its configuration:
```
sudo vi /data/openmrs/supybot/OpenMRSBot.conf
sudo systemctl reload limnoria
sudo systemctl restart limnoria
```
Note that this machine is mostly maintained by Chef. 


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

To restart if it stopped:
```
$ ssh ndu.openmrs.org
$ sudo su root -
# docker start teleirc
```

# Scrum Bot
User: @omrs-scrum-bot

Managed by darius
Pascal has access to the box as well

<https://github.com/djazayeri/openmrs-contrib-scrumbot>


# botbot me Bot
User: @[d__d] 

Provides IRC logs (cloud service)
<https://botbot.me/freenode/openmrs/>
<https://wiki.openmrs.org/x/EQAP>


# statusbot
User: @statusbot

[Status service](Cloud-Services-Status)


# ChanelServ
User: @ChanServ


????

```
[15:04] == ChanServ [ChanServ@services.]
[15:04] ==  realname : Channel Services
[15:04] ==  server   : services. [Atheme IRC Services]
[15:04] == End of WHOIS
```