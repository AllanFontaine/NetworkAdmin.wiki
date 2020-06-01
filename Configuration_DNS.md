### How to configure

docker 
exec -it <nom_Container> bash

bring all the configuration files into etc/bind/ folder
### Config files: <br>
* named.conf	<br>
* named.conf.local <br>
* named.conf.options <br>
#### if you want to change the internal zone of the network <br>	
* db.internal.wt2-1.ephec-ti.be	<br>	
#### if you want to change the external zone of the network: <br>	
* db.wt2-1.ephec-ti.be <br> 
#### if you want to change the default zones used in Bind9: <br>
* named.conf.default-zones <br>	