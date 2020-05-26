# Web service
Here you'll be able to find all the technicals information about the web services that were implemented.

## This wiki is still under construction

### How to install

docker build -t www .

docker run -dit -p 80:80 -p 443:443 www

### How to configure

docker exec -it <nom_Container> bash<br>

Put all the config files in this folder:<br>
/etc/nginx/sites-available/<br>
/etc/nginx/sites-enabled/

### Maintenance operations
service docker status<br>
docker info<br>
ls /etc/nginx/nginx.conf<br>
docker ps
nginx -t

### How can I be sure it works?

#### go to:<br>
https://www.wt2-1.ephec-ti.be/<br>
https://b2b.wt2-1.ephec-ti.be<br>

### Troubleshooting/ debugging