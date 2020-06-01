# Mail services
Here you'll be able to find all the technicals information about the Mail services that were implemented.

## How to install

### /!\ all of those files must be in the same folder

#### pull the image of the mail server: <br>
* sudo docker pull tvial/docker-mailserver:latest

#### download the setup file: <br>
* sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh

#### download the docker-compose.yml of the service: <br>
* sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist

#### download the .env (linked to the configuration file): <br>
* sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

#### download the env-mailserver (the configuration file): <br>
* sudo curl -o env-mailserver https://raw.githubusercontent.com/tomav/docker-mailserver/master/env-mailserver.dist

#### start the mail server: <br>
* docker-compose up -d mail

### How can I be sure it works?
sudo telnet localhost 25 <br>
sudo netstat -tnl