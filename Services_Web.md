# Web service
Here you'll be able to find all the technicals information about the web services that were implemented.

## This wiki is still under construction

### How to install

docker build -t www .

docker run -dit -p 80:80 -p 443:443 www

### How to configure

docker exec -it <nom_Container> bash<br>
/etc/nginx/sites-enabled/default <br>
/etc/nginx/sites-available/default

### Maintenance operations
service docker status<br>
docker info<br>
ls /etc/nginx/nginx.conf<br>
docker ps
### How can I be sure it works?
curl http://localhost:32770 <br>
(go to localhost:32770)

### Troubleshooting/ debugging