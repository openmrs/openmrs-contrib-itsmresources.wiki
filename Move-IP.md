** DO NOT use the ip link command to do the steps below on ubuntu 12.04 **
From old box: sudo ifconfig eth0:2 down
    Remove entry from /etc/network/interfaces
On new box: create new entry in /etc/network/interfaces
    sudo ifup eth0:1

