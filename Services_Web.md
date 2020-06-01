# Web service
Here you'll be able to find all the technicals information about the web services that were implemented.

## How to install

#### first, you have to download the dockerfile, the folders and files from the github at: <br>
NetworkAdmin/Projet admin réseau/DMZ_Emile/Serveur Web/original_www/<br>
#### then run the command to build the docker image: <br>
* docker build -t www . <br>
#### then run the command to run the docker image: <br>
* docker run -dit -p 80:80 -p 443:443 www <br>
#### go into the docker and start the service: <br>
* docker exec -it <id_docker> bash <br>
* service nginx start <br>

### Maintenance operations
service docker status<br>
docker info<br>
ls /etc/nginx/nginx.conf<br>
docker ps <br>
nginx -t

### How can I be sure it works?

#### go to:<br>
https://www.wt2-1.ephec-ti.be/<br>
https://b2b.wt2-1.ephec-ti.be<br>