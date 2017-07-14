# Informations
Ne pas lancer seedbox-docker en root. Seedbox-docker doit être utilisé avec un utilisateur faisant partie du groupe docker.

## Sources
Faire un git clone 
```
git clone https://github.com/Merrick28/seedbox-docker.git
cd seedbox-docker
```
Copier le répertoire userskel avec son arborescence avec le nom du user que vous allez utiliser
```
cp -r userskel <mon_user>
```

## Préparation des mots de passe
Pour le premier utilisateur, lancer la commande
```
htpasswd -c passwd <mon_user>
```
Cela va créer le fichier passwd, et préparer un password chiffré

## Modifier le fichier seedbox.sh
Faire une copie du fichier sample et le rendre exécutable : 
```
cp seedbox.sh.sample seedbox.sh
chmod +x seedbox.sh
```
Les variables à modifier sont :
- BASE_URL : URL de base pour les services (par exemple seedbox.mondomaine.net)
- ADMIN_URL : l'url d'administration (par exemple admin.mondomaine.net)
- MAIL_ADDRESS : adresse mail de contact pour letsencrypt.

## Modifier le fichier docker-compose.yml
Il faut renommer le nom d'utilisateur (steph) par le nom que vous avez choisi lors de la génération du mot de passe.
Il faut aussi remplacer la variable ${passwd_steph} par ${passwd_mon_user}

# Lancement
Il suffit d’exécuter seedbox.sh
```
./seedbox.sh
```
## Sécurisation de portainer
Se rendre sur le page https://<ADMIN_URL>/portainer et suivre les instructions pour choisir un mot de passe

## Création de l'utilisateur ftp

Lancer la commande
```
docker ps
```
pour trouver le nom du container ftp (probablement seedboxdocker_ftp_1)
Se connecter en bash au docker 
```
docker exec -it seedboxdocker_ftp_1 /bin/bash
```
(remplacer le nom du docker si nécessaire)
Ajouter l'utilisateur : 
```
pure-pw useradd mon_user -f /etc/pure-ftpd-passwd/pureftpd.passwd -m -u ftpuser -d /home/ftpusers/mon_user/data
```



