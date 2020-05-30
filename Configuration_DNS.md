### How to configure

docker 
exec -it <nom_Container> bash

bring all the configuration files into etc/bind/ folder
#### Config files:

* db.internal.wt2-1.ephec-ti.be	(if you want to change the internal zone of the network)

* db.wt2-1.ephec-ti.be (if you want to change the external zone of the network)

* named.conf	

* named.conf.default-zones (if you want to change the default zones used in Bind9)	

* named.conf.local	

* named.conf.options