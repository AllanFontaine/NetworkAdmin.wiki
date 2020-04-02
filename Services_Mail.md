# Mail services
Here you'll be able to find all the technicals information about the Mail services that were implemented.

## This wiki is still under construction

### How to install
(sudo) apt-get install postfix

### How to configure
Postfix configuration
* Internet Site
* System mail name
* cd /etc/postfix
* sudo nano main.cf
* mydestination = Remove ubuntu
* mynetworks = 127.0.0.8/8 10.0.0.0/24
* inet_protocols = ipv4
* add "home_mailbox = Maildir/
* sudo service postfix restart
### Maintenance operations
/etc/init.d/postfix restart

### How can I be sure it works?
telnet localhost 25 <br>
netstat -tnl


### Troubleshooting/ debugging