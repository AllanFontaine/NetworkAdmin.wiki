# Mail services
Here you'll be able to find all the technicals information about the Mail services that were implemented.

## This wiki is still under construction

### How to install
sudo docker pull tvial/docker-mailserver:latest

sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh

sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist

sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

sudo curl -o env-mailserver https://raw.githubusercontent.com/tomav/docker-mailserver/master/env-mailserver.dist

### How can I be sure it works?
sudo telnet localhost 25 <br>
sudo netstat -tnl


### Troubleshooting/ debugging