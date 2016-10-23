## SSL/TLS

Configuring SSL/TLS is important and should be done as soon as possible.

This website helps if you are not sure hot configure HTTPS/TLS
<https://mozilla.github.io/server-side-tls/ssl-config-generator/>

# Build instructions etc.

**** UPDATE****
# apt-get update
# apt-get upgrade

(if necessary from previous work) apt-get remove landscape-client

dpkg-reconfigure tzdata

**** CONFIGURE NETWORKING ****
# vi /etc/resolv.conf
# vi /etc/network/interfaces

(+) dns-nameservers 8.8.8.8 8.8.4.4

# vi /etc/network/interfaces
(add ip's)
# ifconfig eth0:0 up

***** IPTABLES*****
# apt-get install iptables-persistent 
    (save rules)
# iptables -A INPUT -p tcp -d 149.165.228.159 --dport 8080 -j ACCEPT
# iptables -A INPUT -p tcp -d (ipaddress) --dport https -j ACCEPT
(repeat)
# iptables-save

***** USERS AND GROUPS *****
# adduser mjdowney
# addgroup admin
# vi /etc/group
   … add mjdowney to admin
passwd -d mjdowney

repeat for other users

**** SUDO ACCESS ****
# visudo
    %admin ALL=(ALL) NOPASSWD:ALL


**** INSTALL HTTPD ****
# apt-get install apache2
# mkdir /opt/www
# mkdir /opt/www/logs
# a2enmod proxy_ajp ssl headers rewrite proxy_http
# vi /etc/apache2/ports.conf
    - NameVirtualHost *:80
# service apache2 restart

**** INSTALL MYSQL ****
# apt-get install mysql-server
Select mysql root password (standard PW per spreadsheet)
# netstat -tap | grep mysql 
confirm mysql is listening



    

