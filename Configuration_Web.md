## How to configure

docker exec -it <nom_Container> bash<br>

### Put all the config files in this folder:<br>
/etc/nginx/sites-available/<br>
/etc/nginx/sites-enabled/<br>

#### if you want to change the current virtualhost of woodytoys websites, you can modify those files:<br>
wt2-1.ephec-ti.be<br>
intranet.wt2-1.ephec-ti.be<br>
b2b.wt2-1.ephec-ti.be<br>

if you want to check the configuration of your files: <br>
* named-checkconf

### if you want to add pages to the websites: <br>
B2B: /var/www/b2b/ <br>
www: /var/www/html/ <br>
intranet: /var/www/intranet/ <br>