---

**Patrycja Drewnowska** 2TM1

19/12/2024

---


# Analyse d'une trace TCP

Voici une trace TCP : 

<img width="1291" alt="image" src="https://github.com/user-attachments/assets/570f4889-b9e9-427f-b1af-6fcab7ea9111" />

## Ouverture de la connexion TCP

Sur les trames **5**, **6** et **7** on peut voir que l'ouverture de la connexion TCP se fait avec un **'Three-way-handshake'**, c'est à dire que : 

1. **Trame 5 [SYN] :** La machine `172.16.75.143` souhaite établir une connexion avec la machine `142.190.62.39`. Pour faire cela, elle va lui envoyer un `SYN` et un numéro de séquence initial de `Seq = 0`. 

2. **Trame 6 [SYN-ACK] :** Ensuite la machine `142.190.62.39` répond en envoyant un `SYN-ACK`. Le `SYN-ACK` sert d'accusé de réception du **SYN** qui a été envoyé dans la trame 5, et il permet également d'ouvrir une connexion TCP dans l'autre sens. Avec `SYN-ACK` un nouveau numéro de séquence initial sera mis, ce numéro de séquence est celui de la machine `142.190.62.39` et il sera donc mis à `Seq = 0` et le numéro du **Ack** correspond au numéro de séquence de la trame précédente + 1 (donc dans notre cas `Ack=1`).


3. **Trame 7 [ACK] :** Et pour finir, la machine `172.16.75.143 va confirmer également la réception du `SYN-ACK` et l'ouverture d'une connexion dans l'autre sens en envoyant un `ACK` à la machine `142.190.62.39`. Ce `ACK` sera envoyé avec un `Seq=1` et `Ack=1`. 

C'étaient donc les 2 étapes d'un **'Three-way-handshake'** qui permet d'établir une connexion TCP.


## Transmission des données TCP

Sur les trames de **8 à 11**, on peut voir l'échange de données entre les deux machines. Voici quelques éléments important à retenir de cette échange : 

* On peut voir ici que c'est le protocole HTTP qui est utilisé pour la transmission des données : 

<img width="1034" alt="image" src="https://github.com/user-attachments/assets/d2ea2bd7-c2d0-4b68-a274-298aad79affb" />
<img width="1065" alt="image" src="https://github.com/user-attachments/assets/76cc9b8a-5a57-46ba-a067-35bf1806e591" />

Le protocole HTTP est utilisé ici car avec TCP car pour une page web il est important de garantir une transmission des données sans pertes ni erreurs et TCP est un protocole fiable et qui garantis que tous les paquets seront bien transmit.


* On peut voir dans le contenu de la trame 8, que les données transmisent ont une taille de 618 bits : 

<img width="620" alt="image" src="https://github.com/user-attachments/assets/f1a95ee5-284d-4d0f-a575-6169a50a07c0" />

Ce nombre est important car lorsque la machine `142.190.62.39` reçevra les données de la machine `172.16.75.143`, elle augmentera son numéro `Ack` en fonction de la taille des données transmisent (donc ici le Ack augmentera de 618). Le nouveau numéro **Ack** sera donc `Ack=619`. 

<img width="1339" alt="image" src="https://github.com/user-attachments/assets/06b03e7f-b36f-40d5-8e61-4a68e1e77703" />


Cette transmision de numéros de séquence est importante car elle permet de vérifier si des paquets se sont perdu en cours de route.



## Fermeture de la connexion TCP

On peut voir la fermeture de la connexion TCP sur les trames **12 à 15** : 

<img width="1289" alt="image" src="https://github.com/user-attachments/assets/f5be62ad-db12-49a7-9d30-6568e26dc0a8" />

1. **TRAME 12 [FIN] :** Ici on peut voir que la machine `172.16.75.143` envoi un `FIN` à la deuxième machine pour demander la fermeture de la connexion.

2. **TRAME 13 [ACK] :** La machine `142.190.62.39` après avoir reçu le `FIN` envoi un `ACK` pour confirmer qu'elle a bien reçu le message et elle va fermer la connexion vers cette machine. 

3. **TRAME 14 [FIN] :** Pour que la connexion soit fermée dans les 2 sens, la machine `142.190.62.39` doit également envoyer un `FIN` afin de demander de fermer cette connexion.

4. **TRAME 15 [ACK] :** La machine `172.16.75.143` confirme la réception du `FIN` en envoyant un `ACK`. La connexion TCP dans les 2 sens est maintenant fermée.


# Analyse d'une trace UDP