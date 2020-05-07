# Mail services
Here you'll be able to find all the technicals information about the Mail services that were implemented.

## This wiki is still under construction

### How to install
sudo docker pull tvial/docker-mailserver:latest

sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh

sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist

sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

sudo curl -o env-mailserver https://raw.githubusercontent.com/tomav/docker-mailserver/master/env-mailserver.dist

### How to configure
Edit the files .env and env-mailserver to your liking:
* .env contains the configuration for docker-compose
* env-mailserver contains the configuration for the mailserver container
*Install docker-compose in the version 1.7 or higher.
#### Start Container
docker-compose up -d mail
#### Create an email account
sudo ./setup.sh email add <"user@domain"> [<"password">]
#### Generate DKIM keys
sudo ./setup.sh config dkim
#### Restart and update the container
docker-compose down
docker pull tvial/docker-mailserver:latest
docker-compose up -d mail
### Maintenance operations
sudo /etc/init.d/postfix restart

### How can I be sure it works?
sudo telnet localhost 25 <br>
sudo netstat -tnl


### Troubleshooting/ debugging