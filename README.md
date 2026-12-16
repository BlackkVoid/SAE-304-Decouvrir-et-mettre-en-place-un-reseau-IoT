# SAÉ304 Découvrir et mettre en place un réseau IoT

Description du projet

Groupe :
 Barkani Mohamed-Amin
 Chassignol Ugo
 Eglin Merlin
 Joyez Florian

> [!Note]
> Objectif du projet :
>
> Deux joueurs vont jouer en réseau à Minecraft Pi Reborn. Quand un joueur joue, il voudra récupérer le plus rapidement possible un diamant qui aura été caché de manière aléatoire afin de gagner la partie.
> 
> Chaque joueur dispose d’un gant connecté qui lui donnera accès à des superpouvoirs et des pièges (malus) contre l’adversaire dans le jeu.
>
> Chaque gant dispose d’un bouton sur chaque doigt (sauf le pouce), chaque appui sur un bouton activera une action dans le jeu. Les gants seront autonomes en énergie avec la connexion d’une batterie sur chaque gant.
>
> Lorsqu'un joueur se déplace, il devra savoir s'il se rapproche ou s'éloigne du diamant. un texte devra s'afficher pour l'informer. S'il est sur le bloc de diamant, le texte devra indiquer aux 2 joueurs, le gagnant.

<img width="650" height="366" alt="image" src="https://github.com/user-attachments/assets/2ae2fb1e-21cd-42ff-853f-0c9abd3a3dea" />

> [!IMPORTANT]
> Indications de mise en fonctionnement :
>
> Il faut au préalable avoir chargé les codes des deux gants connectés (client et serveur)
> Les gants sont pour nous représentés par un micro-controleur ESP8266 connectés à des boutons poussoirs
>
> Après avoir lancé le script python game.py sur le serveur,  un message va s'afficher dans le tchat du jeu, puis l'entièreté de la carte va être effacée. C'est normal, parce qu'une aire de jeu spéciale est construite juste après.
>
> Une fois que l'aire de jeu est générée, un nouveau message dans le tchat indique que la partie commence, les pouvoirs des gants sont alors activés et les deux joueurs peuvent partir à la recherche du bloc de diamant.
>
> Au cours de la partie, des messages s'affichent dans le tchat pour indiquer aux deux joueurs leur distance par rapport au bloc de diamant.
>
> La partie s'arrête dès qu'un deux deux joueurs se place sur le bloc de diamant. Le script game.py se stoppe alors et les pouvoirs de gants également.

> [!WARNING] 
> Faites attention !!! Le bloc de diamant peut apparaître N'IMPORTE OÙ dans l'aire de jeu, même le sol et les plafonds des différents étages (La destruction de l'arène est donc vivement recommandée pour le bon déroulement de la partie. Aussi, n'ayez crainte, vous ne pouvez pas détruire le bloc de diamant et en poser un différent ne casse pas le jeu).
>
> De plus, si les joueurs ne volent pas au moment de la génération de l'aire de jeu, ils tombent dans le vide (fait du à la téléportation impossible).

> [!CAUTION]
> Ce projet n'est pas compatible avec les versions Java ou Bedrock de Minecraft, mais uniquement avec la version Minecraft Pi Reborn !! Pensez à prendre cela en compte lors du déploiement du projet !!

Matériel utilisé:

- 2 Rasberry Pi 4B (serveur et client du serveur Minecraft, le serveur héberge également les scripts python),
- 2 micro-controleurs ESP8266,
- 1 routeur Linksys (pour créer un réseau local, votre box internet fonctionne très bien pour utiliser ce projet),
- 8 boutons poussoir,
- 2 breadboard (pour une connectique plus pratique)

Logiciels utilisés:

- Minecraft Pi Reborn,
- IDE Python,
- Arduino,
- Mosquitto MQTT
 
Minecraft: Pi edition API Python Library (pour le bon fonctionnement des scripts): 
 https://github.com/martinohanlon/mcpi 

 Voir le script en action:
 https://youtu.be/0frpB59Td1Q
 
