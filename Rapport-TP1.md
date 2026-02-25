
Noms des auteurs :  ....................................
Date de réalisation : ....................................


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

_Docker vérifié si l'image "hello-world" est déjà installée sur mon pc. Si pas, il la télécharge et à partir de celle-ci, il crée un container. Un message s'affiche disant que docker fonctionne correctement sur mon pc, puis une fois l'exécution terminée, le container s'arrête.
Cela permet de vérifier si docker est correctement installé sur mon pc_

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ?
 
_d3596d9b7db1 _

2. Quel est son nom ? 

_sweet_roe_

3. Quel est son état ? 

_Exited (0) 2 minutes ago_

4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?
  
_Le nom de l'image est : hello-world_

_Il est écrit qu'elle vient du Docker Hub_

5. Quelle commande le container a-t-il exécuté? 

_La commande exécutée par le container est /hello_

6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique?
 
_Oui_

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

_On y voit le repository, le tag, l'identifiant de l'image, la date de création et la taille de l'image. C'est un peu similaire à la commande précédente mais on n'y voit pas le nom de la commande et le port ni le statut._

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  

_Même infos dans interface graphique_

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

_D'abord, il faut supprimer le container avec la commande : docker rm <ID_CONTAINER>_

_Ensuite on peut supprimer l'image avec la commande : docker rmi <NOM_IMAGE>_

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

_i : Permet de garder l’entrée standard ouverte pour pouvoir interagir avec le container et t alloue un terminal virtuel ubuntu._

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

_bash_

3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 

_Root PID(1) et root PID(9)_
4. Avec quel utilisateur êtes-vous loggé? 

_root_

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

_J'ai fait un apt update pour voir si la maj se lançait et que j'avais bien accès au wifi --> oui. Puis j'ai tapé la commande cat /etc/resolv.conf pour voir qui était mon résolveur --> nameserver 192.168.213.2_

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

_J'ai lancé l'image "bash" puis fait un docker inspect <IDduBash> dans un autre terminal. J'ai obtenu :_

<img width="266" height="24" alt="image" src="https://github.com/user-attachments/assets/7f19b491-f225-40ac-a73d-c02a84f92fa4" />

2.  Votre container a-t'il des **ports** ouverts?  

_Aucun_


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python