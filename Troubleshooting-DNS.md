
# **Situation 1**


## Identification du problème

* Lorsque j'essaie de faire de ping vers google.com depuis `direction` et depuis `atelier` ça ne fonctionne pas et on me dit : 

<img width="588" alt="Capture d’écran 2024-12-15 à 23 15 00" src="https://github.com/user-attachments/assets/2b786f9b-e04f-421b-8bb6-d02d8600e7b9" />

Cela veux dire que l'ordinateur n'arrive pas à trouver l'adresse Ip de www.google.com

* Lorsque j'essaie de faire des pings vers les autres machines du réseau, ça ne fonctionne pas, le réseau n'est pas joignable : 

<img width="588" alt="Capture d’écran 2024-12-15 à 23 45 47" src="https://github.com/user-attachments/assets/c519adaf-26ff-4290-9ef9-7744855163e0" />

* Lorsque je fais un `links` vers google, cela ne me donne aucun résulat : 

<img width="468" alt="Capture d’écran 2024-12-15 à 23 50 06" src="https://github.com/user-attachments/assets/989efffa-7077-4804-9dd6-f6a3219ce662" />
<img width="678" alt="Capture d’écran 2024-12-15 à 23 49 38" src="https://github.com/user-attachments/assets/e0dc9cfa-2c1c-4520-be51-cf0749c1d5a9" />

* Lorsque je fais un `ifconfig` dans l'output de la commande on peut voir que la machine n'a aucune adresse ip ce qui peut expliquer les messages précedant disant que le réseau n'est pas joignable:

<img width="669" alt="Capture d’écran 2024-12-15 à 23 56 46" src="https://github.com/user-attachments/assets/297ad1ea-d30e-4ed4-aa56-d81a8c4599a0" />



## Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 



## Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 



## Description du problème 
Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 



## Proposition de solution 
Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 