## Find which TCP ports are listening in a server

`$ sudo netstat -lnpt`

## Find location of logs from a certain application

`$ sudo lsof -p <pid> | fgrep log`

## Close a hung SSH connection

`\n~.` as in `<enter> tilde dot`

## Find big folders and files

`du -a /var | sort -n -r | head -n 10`