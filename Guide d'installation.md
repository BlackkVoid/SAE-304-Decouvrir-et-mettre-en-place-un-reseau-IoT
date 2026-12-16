Matériel requis : 

- 2 Rasberry Pi 4B (serveur et client du serveur Minecraft, le serveur héberge également les scripts python),
- 2 micro-controleurs ESP8266 (point central d'un gant connecté),
- 8 boutons poussoir,
- 2 breadboard (pour une connectique plus pratique)
- De quoi connecter les raspberry Pi et micro-controleur (réseau WiFi)


Branchements nécessaires :

Il vous faut connecter les boutons poussoirs aux micro-controleurs, 4 à chacun

Vos deux Raspberry Pi doivent se trouver dans le même réseau et être capables de communiquer entre eux
Minecraft Pi Reborn doit également être installé sur les deux appareils via ce github : https://github.com/MCPI-Revival/minecraft-pi-reborn



Mise en fonctionnement : 

1. Téléchargez les codes des deux micro-controleurs ainsi que le dossier scriptPython sur votre Raspberry Pi qui hébergera la partie.
2. Flashez les codes des gants, le code serveur sur le gant du joueur sur le serveur et le code client sur le gant de l'autre joueur.
3. Lancez Minecraft Pi Reborn sur les deux Raspberry Pi, lancez un monde avec le serveur et connectez vous en LAN à ce monde avec le client.
4. Une fois que les deux joueurs sont connectés, vous pouvez lancer le scrypt game.py avec : python3 __Path_to_downloads_folder__/scriptPython/game.py
5. La partie commence ! Bon jeu
