# DNS services
Here you'll be able to find all the technicals information about the DNS services that were implemented.

## How to install
#### first, you have to download the dockerfile, the folders and files from the github at: <br>
NetworkAdmin/Projet admin réseau/DMZ_Emile/SOA/ <br>
#### then run the command to build the docker image: <br>
* docker build -t soa . <br>
#### then run the command to run the docker image: <br>
* docker run -dit -p 53:53/udp soa <br>
#### go into the docker and start the service: <br>
* docker exec -it <id_docker> bash <br>
* service bind9 start <br>

## Maintenance operations

## How can I be sure it works?
On vps, exec a user and dig@ip

