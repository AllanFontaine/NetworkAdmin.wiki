# Installation

## DNS

`docker build -t soa .`

`docker run -dit -p 53:53/udp soa`

## Web

`docker build -t www .`

`docker run -dit -p 80:80 -p 443:443 www`

## Mail

`sudo docker pull tvial/docker-mailserver:latest`

`sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh`

`sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist`

`sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist`

`sudo curl -o env-mailserver https://raw.githubusercontent.com/tomav/docker-mailserver/master/env-mailserver.dist`

## VOIP

`cd /usr/src/asterisk-17.4.0/contrib/scripts`
`./install_prereq install`
`./configure`
`make menuselect`
`make && make install`
`make samples`
`make config`
`make install-logrotate`