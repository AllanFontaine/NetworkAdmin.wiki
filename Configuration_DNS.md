### How to configure
Execute the container :

docker 
exec -it <nom_Container> bash

Then, bring all the configuration files into etc/bind/ folder
### Config files: <br>
* named.conf	<br>
* named.conf.local <br>
* named.conf.options <br>
#### If you want to change the internal zone of the network: <br>	
* db.internal.wt2-1.ephec-ti.be	<br>	
#### If you want to change the external zone of the network: <br>	
* db.wt2-1.ephec-ti.be <br> 
#### If you want to change the default zones used in Bind9: <br>
* named.conf.default-zones <br>	