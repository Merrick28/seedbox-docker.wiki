# Envoi des mails

Pour envoyer des mails depuis un container (sickrage, ...), le hôte smtp est **postfix** sur le port 25

# Rutorrent et scgi

Pour chaque service devant accéder à rtorrent, vous devez utiliser l'adresse **scgi://rutorrent-username:5000/** (en remplaçant bien sur username par le nom d'utilisateur)