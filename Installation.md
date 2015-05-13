**1. Installation de l'hôte**

* télécharger l'image Hypriot:

``` http://downloads.hypriot.com/hypriot-rpi-20150416-201537.img.zip ```

* Décompresser l'archive:

``` gunzip ~/hypriot-rpi-20150416-201537.img.zip ```

* Brancher sa carte mémoire sur l'ordinateur
* identifier sa carte (et ses partitions):

``` df -h ```

* le nom système des partitions de la carte SD (par exemple /dev/mmcblk1 ou /dev/sdc1). Si vous avez déjà créé des partitions sur votre carte SD, il peut y en avoir plusieurs ;
On démonte la ou les partitions montées de la carte SD par:

```
umount /dev/mmcblk0p1
umount /dev/mmcblk0p2
```
 (la 2e partie de la commande étant le nom détecté précédemment).  ;
* On va maintenant copier l'image système de la distribution pour le Raspberry Pi sur la carte SD. Comme on va écrire sur toute la carte, il faut bien rentrer le nom de la carte et pas d'une partition, c'est à dire enlever le chiffre au bout du nom des partition (par exemple sdc, pas sdc1 ou mmcblk0 mais pas mmcblk0p1). Tapez la commande :

``` 
dd bs=4M if=~/hypriot-rpi-20150416-201537.img of=/dev/mmcblk0
``` 

où if est suivi du chemin vers l'image et of est suivi nom système du mount /dev/mmcblk0 la carte SD.

* Il ne reste plus qu'à attendre 5 à 10 min que la copie sur la carte s'effectue.

* Insérer maintenant la carte dans le Raspberry Pi, brancher un cable ethernet relier à votre réseau, si vous ne connaissait pas par avance l'IP de votre Raspberry, branchez un clavier et un écran.

* Démarrer la bête...  

* Connecter vous via votre pc en ssh au raspberry:

> Pour ceux qui n'ont pas L'iP du raspberry (donc connecté à son écran et clavier) faites un: ``` sudo ifconfig ``` et récupérer son IP eth0

``` ssh pi@votre_ip ```

mot de passe: raspberry

connection en root: 
``` sudo -s ```

mot de passe: hypriot
 

