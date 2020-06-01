## How to configure?
All the configurations files for VoIP are located in the `etc/asterisk` folder on the VPS.

*This part is made in French for more simplicity for us and the corrector.* 

Nous avons configurer les fichiers suivants : 

* `extensions.conf`<br>
    Ce fichier contient le plan de numérotation et la logique que celui-ci doit respecter. Il consiste en plusieurs contextes qui représentent des plan de numérotation différent en fonction des contraintes demandées ainsi que dépendemment de l'user. 
* `sip.conf`<br>
    Ce fichier contient la configuration de base du protocle SIP d'asterisk.
* `queues.conf`<br>
    Ce fichier est utilisé pour configurer le système de file d'attente pour les appels. On le configure par exemple pour permettre un appel groupé sur un service afin d'atteindre la première personnes disponible. 
* `users.conf`<br>
    Ce fichier est le fichier de configuration de base pour définir les users et leurs modes de fonctionnement.
* `res_parking.conf`<br>
    Ce fichier est utilisé pour configurer la notion de "parking". Le principe est de "parker" des appels dans le parking afin d'en permettre la redirection (ici par le biais de la secrétaire vers le directeur).
* `voicemail.conf`<br>
    Ce fichier est utilisé pour configurer les boites vocales des users.
* `features.conf`<br>
    Ce fichier peremt de définir la lgique de sortie du parking, ici géré par la secrétaire. En fonction de ce qu'elle tape sur son sip phone, elle peut rediriger l'appel complètement sans être dans la conversation ou encore suivre l'appelant dans son appel.
* `logger.conf`<br>
    Ce fichier permet de configurer les logs d'asterisk ainsi que leur niveau de verbosité (c-à-d, la quantité d'informations fournies).
* `iax.conf`<br>
    Ce fichier permet de configurer le protocole d'interconnexion de deux services asterisk avec leurs plan de numérotation propre.
* `rtp.conf`<br>
    Ce fichier permet de définir les ports disponibles pour les appareils sip.

D'autres fichiers peuvent être configuré pour aller plus loin mais dans le cadre du projet, les configurations présentées sont suffisantes.