# Documentation seedbox_docker

### Prerequis

Votre machine doit contenir : 
 - docker
 - docker-compose
 - htpasswd (peut être installé avec httpd-utils pour RedHat/Centos ou apache2-utils pour Debian/Ubuntu)
 - le user qui va lancer la commande doit être dans le groupe docker

Pour Ubuntu 16.10 : 
```
sudo apt-get update
sudo apt-get install -y docker.io apache2-utils docker-compose
sudo usermod -aG docker $USER
```

 - une fois le user ajouté dans le groupe docker, vous devez vous déloguer/reloguer pour appliquer le changement

### Configuration

Copier le fichier vars-default en vars
```
cp vars-default vars
```
Editez le selon vos besoins

* BASE_URL : L'URL de base qui servira de point d'entrée pour vos utilisateurs
* ADMIN_URL : L'URL d'administration. Uniquement utilisée pour accéder au frontend traefik et portainer
* PASSWD_FILE : nom et emplacement du fichier de password (peut être laissé en l'état)
* MAIL_ADDRESS : un adresse mail de contact pour Letsencrypt (certificats ssl)
* CONFIG_DIR : le dossier qui va contenir la configuration des outils commun (traefik, portainer, et pure-ftp)
* DATA_DIR : le dossier qui recevra toutes les données utilisateur. Pour chaque utilisateur on créera un sous dossier, qui comprendra lui même un dossier config, et un dossier data

### Premier lancement

Il suffit de lancer
```
./seedbox.sh
```

Lors du premier lancement, il vous sera demandé de choisir un mot de passe pour l'utilisateur admin. C'est ce mot de passe qui permettra d'accéder à l'interface web de traefik (https://ADMIN_URL/)
Une fois lancé, il faut se connecter sur portainer (https://ADMIN_URL/portainer) pour choisir un mot de passe admin.

## Mode non interactif

### Ajout d'un utilisateur

```
./seedbox.sh --adduser USERNAME
```
Cette commande va créer tout le nécessaire pour l'utilisateur USERNAME. Vous devrez relancer le server avec la commande
```
./seedbox.sh --restart
```

Les URL d'accès à ces services sont : 
* rutorrent : https://BASE_URL/USERNAME_rutorrent
* sickrage : https://BASE_URL/USERNAME_sickrage
* medusa : https://BASE_URL/USERNAME_medusa
* couchpotato: https://BASE_URL/USERNAME_couchpotato

### Suppression d'un utilisateur

```
./seedbox.sh --deluser USERNAME
```
Supprime l'utilisateur (attention, pas de confirmation).
Les répertoires config et data de l'utilisateur sont conservés.
Vous devrez relancer le server avec la commande
```
./seedbox.sh --restart
```

### Actions de démarrage

```
./seedbox.sh => équivaut à ./seedbox.sh --start
./seedbox.sh --start => démarre tous les services
./seedbox.sh --stop => arrête tous les services
./seedbox.sh --restart => redémarre tous les services
```

### Mise à jour des containers

Pour mettre à jour tous les containers dans la dernière version disponible, vous pouvez utiliser la commande
```
./seedbox.sh --maj
```
Vous devrez relancer le server avec la commande
```
./seedbox.sh --restart
```

### Gestion des quotas

Par défaut, tous les téléchargements se font dans DATA_DIR. Si vous souhaitez ajouter des quotas à un utilisateur : 
- avant de créer l'utilisateur via seedbox.sh
- créer un lvm de la taille souhaitée
- créer le répertoire DATA_DIR/USERNAME/data
- monter le volume précédemment créé dans ce répertoire
- lancer la création d'utilisateur via seedbox.sh