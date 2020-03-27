# Web service
Here you'll be able to find all the technicals information about the web services that were implemented.

## This wiki is still under construction

### How to install
docker run --name mynginx -P -d nginx
<br> or 
(docker-compose up -d web)

### How to configure
/etc/nginx/sites-enabled/default <br>
/etc/nginx/sites-available/default

### Maintenance operations
service docker status
docker info
ls /etc/nginx/nginx.conf
docker ps
### How can I be sure it works?
curl http://localhost:32770 <br>
(go to localhost:32770)

### Troubleshooting/ debugging