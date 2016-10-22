# Location
  - Staging:
  - Production: batouri

# Description of the service

# How to access it

# How to restart it

``
sudo su - node # login shell
cd /opt/id/
pkill -TERM node # kill node if it's running (gracefully)
./start.sh
tail -f nohup.out # if things don’t seem to work or you want to verify it restarted. Give it about 30s to a minute and it should be up.
exit
```

Or:
```
sudo su - node
/opt/id/stop.sh
/opt/id/start.sh
```

# Logs location
