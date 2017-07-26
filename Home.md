# Documentation seedbox_docker

### configuration

Editez le fichier seedbox.sh pour changer les variables selon votre configuation : 

* BASE_URL : L'URL de base qui servira de point d'entrée pour vos utilisateurs
* ADMIN_URL : L'URL d'administration. Uniquement utilisée pour accéder au frontend traefik et portainer
* PASSWD_FILE : nom et emplacement du fichier de password (peut être laissé en l'état)
* MAIL_ADDRESS : un adresse mail de contact pour Letsencrypt (certificats ssl)
* CONFIG_DIR : le dossier qui va contenir la configuration des outils commun (traefik, portainer, et pure-ftp)
* DATA_DIR : le dossier qui recevra toutes les données utilisateur. Pour chaque utilisateur on créera un sous dossier, qui comprendra lui même un dossier config, et un dossier data


