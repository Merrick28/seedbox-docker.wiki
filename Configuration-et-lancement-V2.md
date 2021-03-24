# Documentation seedbox_docker

### Prerequis

Votre machine doit contenir : 
 - docker (doc pour ubuntu ici : https://docs.docker.com/engine/install/ubuntu/ et pour debian : https://docs.docker.com/engine/install/debian/)
 - docker-compose 
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
 - htpasswd (peut être installé avec httpd-utils pour RedHat/Centos ou apache2-utils pour Debian/Ubuntu)
 - le user qui va lancer la commande doit être dans le groupe docker
```
usermod -aG docker ${USER}
```
 - une fois le user ajouté dans le groupe docker, vous devez vous déloguer/reloguer pour appliquer le changement
 - régler son dns pour faire pointer deux domaines (ou sous domaines) vers l'ip de votre serveur (par exemple administration.mondomaine.com et seedbox.mondomaine.com)

### Cloner le projet dans le répertoire de votre choix

```
cd monrep 
git clone https://github.com/Merrick28/seedbox-docker.git
cd seedbox-docker
```

### Configuration

Copier le fichier vars-default en vars
```
cp vars-default vars
```
Editez le selon vos besoins

* BASE_URL : L'URL de base qui servira de point d'entrée pour vos utilisateurs (par exemple : seedbox.mondomaine.com)
* ADMIN_URL : L'URL d'administration. Uniquement utilisée pour accéder au frontend traefik et portainer (par exemple : administration.mondomaine.com)
* PASSWD_FILE : nom et emplacement du fichier de password (peut être laissé en l'état)
* MAIL_ADDRESS : un adresse mail de contact **valide** pour Letsencrypt (certificats ssl)
* CONFIG_DIR : le dossier qui va contenir la configuration des outils commun (traefik, portainer, et pure-ftp). Par exemple : /home/user/seedbox/config
* DATA_DIR : le dossier qui recevra toutes les données utilisateur. Pour chaque utilisateur on créera un sous dossier, qui comprendra lui même un dossier config, et un dossier data. Par exemple, /home/user/seedbox/data

### Premier lancement

Il suffit de lancer
```
./seedbox.sh
```

ATTENTION ! Le script peut être lancé par un user classique appartenant au groupe docker. Il est conseillé d'éviter de le lancer depuis root.

Lors du premier lancement, il vous sera demandé de choisir un mot de passe pour l'utilisateur admin. C'est ce mot de passe qui permettra d'accéder à l'interface web de traefik (https://ADMIN_URL/)
Une fois lancé, il faut se connecter sur portainer (https://ADMIN_URL/portainer) pour choisir un mot de passe admin. Cette opération doit être réalisée rapidement, sinon portainer reste ouvert et sans protection.

Une fois que c'est fait, vous pouvez relancer le script en mode interactif et vous laisser guider
```
./seedbox.sh
```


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