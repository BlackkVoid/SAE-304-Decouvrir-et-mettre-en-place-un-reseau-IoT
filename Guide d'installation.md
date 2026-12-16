Matériel requis : 

- 2 Rasberry Pi 4B (serveur et client du serveur Minecraft, le serveur héberge également les scripts python),
- 2 micro-controleurs ESP8266 (point central d'un gant connecté),
- 8 boutons poussoir,
- 2 breadboard (pour une connectique plus pratique)
- De quoi connecter les raspberry Pi et micro-controleur (réseau WiFi)

> [!IMPORTANT]
> Prérequis avant le lancement :
>
> Il vous faut connecter les boutons poussoirs aux micro-controleurs, 4 à chacun, respectivement sur D4,D1,D2 et D3 (dans cet ordre).  
> Il faut également que le réseau WiFi permette la communication de tous les appareils (Raspberry Pi et micro-controleurs).  
> Minecraft Pi Reborn doit être installé sur les deux appareils via ce github : https://github.com/MCPI-Revival/minecraft-pi-reborn
> Le Raspberry Pi serveur doit avoir python3 d'installé  
> Un serveur MQTT doit être présent dans le réseau (il peut être sur l'un des Raspberry Pi ou sur une autre machine)


Mise en fonctionnement : 

1. Téléchargez les codes des deux micro-controleurs ainsi que le dossier scriptPython sur votre Raspberry Pi qui hébergera la partie.
2. Remplacez le ssid, le broker mqtt et les identifiants mqtt dans le code des gants.
3. Flashez les codes des gants, le code serveur sur le gant du joueur sur le serveur et le code client sur le gant de l'autre joueur.
4. Lancez Minecraft Pi Reborn sur les deux Raspberry Pi, lancez un monde avec le serveur et connectez vous en LAN à ce monde avec le client.
5. Une fois que les deux joueurs sont connectés, vous pouvez lancer le script game.py sur le Raspberry Pi serveur avec : python3 __Path_to_downloads_folder__/scriptPython/game.py
6. La partie commence ! Bon jeu !
