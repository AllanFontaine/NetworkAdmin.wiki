# Ameliorations
Nous avons envisagées plusieurs améliorations par service, nous les avons cités ci-dessous :

## DNS
* Réaliser un reverse DNS.
* Mettre en place DNSSEC.

## Web
* Connecter la DB aux sites intranet et B2B.
* Mise en place d'un proxy .

## Mail
* Augmenter la sécurisation de la boite mail.

## VOIP
* Configurer le fichier musiconhold.conf pour que celui-ci puisse prendre des musiques custom. C'est utile pour par exemple fournir un message publicitaire lorsque le téléphone sonne mais n'est pas encore décroché.
* Configurer un gotoif dans extensions.conf pour définir des heures d'ouvertures ou les services voip de woodytoys sont indisponibles depuis l'extérieur (heures d'ouvertures, ..)
* Configurer une connexion SIP plus sécurisée
* Configurer l'envoi de mail lors de l'enregistrement d'un message dans la boite vocale.