### How to configure
Edit the files .env and env-mailserver to your liking:
* .env contains the configuration for docker-compose
* env-mailserver contains the configuration for the mailserver container
*Install docker-compose in the version 1.7 or higher.
#### Start Container
* docker-compose up -d mail
#### Create an email account
* sudo ./setup.sh email add <"user@domain"> [<"password">]
#### Create an email account
* sudo ./setup.sh email delete <"user@domain">
#### Generate DKIM keys
* sudo ./setup.sh config dkim
#### Restart and update the container
* docker-compose down
* docker pull tvial/docker-mailserver:latest
docker-compose up -d mail
### Maintenance operations
* sudo /etc/init.d/postfix restart