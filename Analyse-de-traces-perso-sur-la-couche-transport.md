---

**Patrycja Drewnowska** 2TM1

19/12/2024

---


# Analyse d'une trace TCP

Voici une trace TCP : 

<img width="1291" alt="image" src="https://github.com/user-attachments/assets/570f4889-b9e9-427f-b1af-6fcab7ea9111" />

## Ouverture de la connexion TCP

Sur les trames 5, 6 et 7 on peut voir que l'ouverture de la connexion TCP se fait avec un **'Three-way-handshake'**, c'est à dire que : 

* La machine `172.16.75.143` souhaite établir une connexion avec la machine `142.190.62.39` et pour faire cela elle va lui envoyer un `SYN` avec un numéro de séquence ici `seq = 0`. Cette étape est réalisée dans la trame 5.
* Ensuite la machine `142.190.62.39` pour confirmer la réception du SYN de la machine `172.16.75.143` et pour valider la connexion dans ce sens va lui envoyer un `ACK`. Mais pour que la machine `142.190.62.39` puisse également ouvrir une connextion dans l'autre sens, elle va envoyer un `SYN` à la machine `172.16.75.143`. Le `SYN-ACK` va être envoyé avec un numéro de séquence et un numéro d'acknolegement. `Seq` va être égal au numéro de séquence initial de la machine `142.190.62.39` donc `Seq=0` et `Ack` va être égal au numéro de séquence de la machine `172.16.75.143` + 1 donc dans notre cas `Ack = 1`. Cette étape est réalisée dans la trame 6.
* Et pour finir, la machine `172.16.75.143 va renvoyer un `ACK` à la machine `142.190.62.39` pour confirmer la réception de son SYN et pour confirmer l'ouverture d'une connexion dans ce sens. `Seq =1` et `Ack=1`. Cette étape est réalisée dans la trame 7.


## Transmission des données TCP

Sur les trames de 8 à 11 sont les trames sur lesquelles la machine `172.16.75.143` et la machine `142.190.62.39` s'échangent des données. On peut le voir avec numéros de `Seq` et `Ack` qui ont fortement augmenté c'est parce chaque ACK confirme la réception des données et les numéros `Seq` et `Ack` augmentent en fonction de la taille des segments de données envoyés.

On peut voir ici que c'est le protocole HTTP qui est utilisé pour la transmission des données : 

<img width="1034" alt="image" src="https://github.com/user-attachments/assets/d2ea2bd7-c2d0-4b68-a274-298aad79affb" />
<img width="1065" alt="image" src="https://github.com/user-attachments/assets/76cc9b8a-5a57-46ba-a067-35bf1806e591" />

Le protocole HTTP est utilisé ici car avec TCP car il est important de garantir une transmission des pages web sans pertes ni erreurs et TCP est un protocole fiable et qui guarantis que tous les paquets seront bien transmit.


On peut voir dans le contenu de la trame 8, que les données transmisent ont une taille de 618 bits : 

<img width="620" alt="image" src="https://github.com/user-attachments/assets/f1a95ee5-284d-4d0f-a575-6169a50a07c0" />

Ce nombre est important car lorsque la machine `142.190.62.39` reçevra les données de la machine `172.16.75.143`, elle augmentera le numéro `Ack` de la taille des données transmisent (donc ici le Ack augmentera de 618). Le numéro de séquence de la machine qui émet les donnée étais `Seq=1` et donc cela est donc normal d'avoir `Ack=619` de la part de la machine receptrice. 

<img width="1339" alt="image" src="https://github.com/user-attachments/assets/06b03e7f-b36f-40d5-8e61-4a68e1e77703" />


Cette transmision de numéros de séquence permet de vérifier si des paquets se sont perdu en cours de route.



## Fermeture de la connexion TCP

On peut voir la fermeture de la connexion TCP sur les trames 12 à 15 : 

<img width="1289" alt="image" src="https://github.com/user-attachments/assets/f5be62ad-db12-49a7-9d30-6568e26dc0a8" />




# Analyse d'une trace UDP