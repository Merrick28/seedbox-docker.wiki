# Informations
Ne pas lancer seedbox-docker en root. Seedbox-docker doit être utilisé avec un utilisateur faisant partie du groupe docker.

## Sources
Faire un git clone 
```
git clone https://github.com/Merrick28/seedbox-docker.git
cd seedbox-docker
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
Il faut aussi remplacer la variable ${passwd_steph} par ${passwd_username}

# Lancement
Il suffit d’exécuter seedbox.sh
```
./seedbox.sh
```



