# Database
Here you'll be able to find all the technicals information about the Database that were implemented.

## How to install
#### first, you have to download the dockerfile, the folders and files from the github at: <br>
NetworkAdmin/Projet admin réseau/Données_Critiques_Tom/DB/ <br>
#### then run the command to build the docker image: <br>
* docker build -t db . <br>
#### then run the command to run the docker image: <br>
* docker run --name database --network dmz-swarm -e MYSQL_ROOT_PASSWORD=admin -d db <br>

### if you want to add more tables or data in the database: <br>
#### go into the docker and start the service: <br>
* docker exec -it <id_docker> bash <br>
* mariadb -u -root -p (password)
#### in MariaDB:
* use woodyToys <br>

after that, you can type your SQL request 

