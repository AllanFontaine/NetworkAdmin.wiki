# DNS services
Here you'll be able to find all the technicals information about the DNS services that were implemented.

## This wiki is still under construction

### How to install
docker build -t soa .

docker run -dit -p 53:53/udp soa

### How to configure

docker exec -it <nom_Container> bash

bring all the configuration files into etc/bind/ folder
#### Config files:

* db.internal.wt2-1.ephec-ti.be	

* db.wt2-1.ephec-ti.be	

* named.conf	

* named.conf.default-zone	

* named.conf.local	

* named.conf.options

### Maintenance operations

### How can I be sure it works?
On vps, exec a user and dig@ip

### Troubleshooting/ debugging

### DialPlan

|__User__|__Dial__|__What are their rights__|
| :----: | :----: | :----: |
|Directeur| 1100 | Peut joindre tout le monde mais ne peut être joint que par la secrétaire |
