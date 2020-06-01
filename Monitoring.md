# Monitoring

## DNS
* Voir les stats de bind9 dans ""named.conf"
* Exec bind9-query /var/net-snmp/bind96-stats-get.sh incoming_requests:query

## Web
* On peut utiliser le service de metrique disponible via NGINX lui-même pour monitorer plusieurs aspects comme : Request rate, Response Time, Response size, Active connections, ...

## Mail
* Nagios
* Utilisation de software tiers tel que [solarwind](https://www.solarwinds.com/fr/server-application-monitor/use-cases/email-monitor)

## VoIP
* Nagios pour la documentation
* On peut aussi lire la documentation directement dans les fichiers de config et via les logs qui sont configurer dans logger.conf.
* Utilisation d'un logiciel tiers tel que : [Voip Monitor](https://www.voipmonitor.org/)
* Configuration du MAI, manager interface.