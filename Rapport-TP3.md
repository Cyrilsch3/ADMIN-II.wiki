# TP3 : Sécurisation des VPS

Noms des auteurs :  ....................................
Date de réalisation : ....................................
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [X] Mettre à jour le système d'exploitation

```
sudo apt update && sudo apt upgrade
```

- [X] Modifier le port d'écoute SSH par défaut.  

Avant tout, il faut ouvrir le nouveau port d'écoute sur le pare feu. 
Pour cela : 

```
sudo iptables -A INPUT -p tcp --dport XXXXX -j ACCEPT
```
Puis aller modifier le port actuel dans /etc/ssh/sshd_config (bien retirer le # sur la ligne du port)

```
Include /etc/ssh/sshd_config.d/*.conf

Port XXXXX
#AddressFamily any
#ListenAddress 0.0.0.0
#ListenAddress ::
```

Et enfin redémarrer le service ssh pour qu'il écoute le nouveau port : 

```
sudo systemctl restart ssh
```

Pour vérifier que le port à bien été changer et qu'il est ouvert sur le Firewall, pour éviter de bloquer son vps, il est recommandé de ne pas se déconnecté de sa session actuelle et de se connecter à une autre session en parallèle avec le nouveau port. Si cela est un succès, alors le port à bien été changé.

- [X] Créer un utilisateur avec des droits restreints

Création d'un nouveau user : 

```
sudo adduser cyril
```
L'ajouter au groupe docker : 

```
sudo usermod -aG docker cyril
```

Connection au vps réussie depuis le nouveau user : 

<img width="636" height="41" alt="image" src="https://github.com/user-attachments/assets/fc5fc30c-a668-482d-91cc-eb8b3ad1a8ae" />

- [X] Désactiver l'accès SSH de l'utilisateur ```root```

Dans le ficher /etc/ssh/sshd_config, supprimer le # avant : 

```
PermitRootLogin no
```

Puis :

```
sudo systemctl restart ssh
```

Pour mettre les paramètres ssh à jour. 

- [X] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

- [X] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```
Modifier ce fichier en mettant ceci : 

```
[sshd]
enabled = true
port = ssh
filter = sshd
maxretry = 3
findtime = 5m
bantime  = 30m
```

Puis pour terminer : 
 
```
sudo systemctl restart fail2ban
```

## 2. Mise en place de l'authentification SSH par clé

```
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Placer la clé dans le fichier

```
chmod 600 ~/.ssh/authorized_keys
```

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 