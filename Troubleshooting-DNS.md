---

**Patrycja Drewnowska** 2TM1 

17/12/2024

---


# **Situation 1**


## Identification du problème

* Lorsque j'essaie de faire un ping vers `google.com` depuis `direction` et depuis `atelier` ça ne fonctionne pas et je reçois ce message : 

<img width="588" alt="Capture d’écran 2024-12-15 à 23 15 00" src="https://github.com/user-attachments/assets/2b786f9b-e04f-421b-8bb6-d02d8600e7b9" />

Cela veux dire que l'ordinateur n'arrive pas à trouver l'adresse Ip de `www.google.com`.


* Lorsque je fais un `links` vers **google**, cela ne me donne aucun résultat : 

<img width="510" alt="Capture d’écran 2024-12-16 à 11 07 04" src="https://github.com/user-attachments/assets/bb159532-b91c-4f5b-bda5-4157aa3a1b73" />

* Lorsque j'essaye de faire les mêmes commandes pour la page `www.woodytoys.lab` cela me donne également aucun résultat : 


<img width="615" alt="Capture d’écran 2024-12-16 à 11 26 49" src="https://github.com/user-attachments/assets/0c391a50-0f93-4311-939f-27d26c2de449" />


## Collecte des symptômes


Pour résoudre ce problème, on va devoir faire une série de vérifications:

### Sur la machien 'direction':

* Tout d'abord, on va essayer de se connecter à `www.google.com` via le serveur DNS (qui se trouve sur le **resolver**), pour cela il faut faire la commande suivante : `dig @192.168.0.2 www.google.com` et elle donne ce résultat:

<img width="764" alt="Capture d’écran 2024-12-16 à 11 34 47" src="https://github.com/user-attachments/assets/317e03a1-332c-46ae-b32d-43792bbf2d4d" />


Via le résultat de cette commande on peut voir que le DNS refuse de répondre à la requête pour accéder à `www.google.com`. Cela peut être dû à une mauvaise configuration du **resolver**.

* Si maintenant j'essaye de passer par un DNS public comme `8.8.8.8` voici le résultat de la commande `dig @8.8.8.8 www.google.com` : 

<img width="722" alt="image" src="https://github.com/user-attachments/assets/8bff262c-e432-446d-8ece-03e331d77325" />

La commande fonctionne et le résultat de la commande nous donne les adresses Ip de `www.google.com`. Nous allons donc maintenant essayer de pinger une des adresse Ip obtenue pour `google.com`, prenons la première adresse `173.194.76.105`: 

<img width="722" alt="Capture d’écran 2024-12-16 à 11 59 04" src="https://github.com/user-attachments/assets/d526dece-6161-41a8-ab2f-2e3bc3afb21f" />

On peut voir que tout fonctionne correctement. Le problème viens donc de notre DNS (sur le resolver) qui ne transforme pas les nom en adresses IP. 

* Lorsqu'on capture une trace Wireshark en faisant le ping vers `www.google.com` on obtient ça : 
<img width="798" alt="image" src="https://github.com/user-attachments/assets/5be1fa38-f1da-4ad7-a5cd-2597c7aba0d3" />

On peut donc voir que le DNS qui se trouve sur la machine `192.168.0.2` (qui est le resolver) fonctionne mais refuse de traiter la requête. 




## Description du problème 

Sur la machine `resolver` dans le fichier `/etc/bind/named.conf` on peut voir que le fichier a été mal configuré. On peut voir que ce sont les machines qui se trouvent dans le réseaux 192.168.1.0/24 qui peuvent faire des requêtes récursives sur le DNS alors que les machines de notre réseau se trouvent dans le réseau 192.168.0.0/24. Il étais donc effectivement impossible pour les machines `direction` et `atelier` de se connecter à internet.

<img width="798" alt="image" src="https://github.com/user-attachments/assets/47e15299-66ad-46b1-a5f6-d46dcdf64e36" />


## Proposition de solution 

Pour régler le problème et permettre à toutes les machines du réseau de se connecter à internet il suffit de modifier le fichier `/etc/bind/named.conf` qui se trouve sur le `resolver` en utilisant la commande **nano named.conf** et de faire : 

* _**allow-recursion {192.168.0.0/24; 127.0.0.1/32;};**_

Il faut ensuite redémarrer la machine **resolver** et relancer `named` sur la machine pour que les modifications soient appliquées.

Maintenant lorsqu'on fait un `ping www.google.com` on peut voir que ça fonctionne et le problèmes avec le DNS à été résolu.

<img width="856" alt="image" src="https://github.com/user-attachments/assets/f2bbd530-d5fc-488e-a7c6-50457b374685" />

Le ping fonctionne également avec www.woodytoys.lab : 

<img width="856" alt="image" src="https://github.com/user-attachments/assets/9fdb12b7-8da7-451b-b305-1101198ef837" />


# **Situation 2**

## Identification du problème

* Lorsque je fais un `ping www.google.com` tout fonctionne correctement : 

<img width="850" alt="image" src="https://github.com/user-attachments/assets/06d01991-240b-4adb-924b-829170f9c1b3" />


Alors que lorsque je fais un `ping www.woodytoys.lab` ça ne fonctionne pas : 

<img width="850" alt="image" src="https://github.com/user-attachments/assets/eab9a91f-b6e1-4e05-bd13-97385d3d1673" />

Le problème semble donc venir du réseau local.

## Collecte des symptômes

### Sur la machine 'direction'

* Lorsque je fais un `dig @192.168.0.2 www.woodytoys.lab` donc en passant par le **resolver**, cela ne fonctionne pas car je ne reçois aucune adresse ip pour www.woodytoys.lab : 

<img width="1216" alt="image" src="https://github.com/user-attachments/assets/40db4b8f-f6c1-4784-97e0-37a9ebf19c0d" />

* Lorsque je fais un `dig @192.168.0.3 www.woodytoys.lab` donc en passant par le **SOA**, cela ne fonctionne toujours pas, mais le message est différent, il me dit que la connexion a été refusée : 

<img width="1216" alt="image" src="https://github.com/user-attachments/assets/712f359e-ad1d-415d-ac34-145d87b5f42b" />


### Sur la machine 'SOA'

Lorsque je fais un `dig www.woodytoys.lab` sur le SOA, ça fonctionne, j'obtiens une adresse Ip pour `www.woodytoys.lab` : 

<img width="1127" alt="image" src="https://github.com/user-attachments/assets/8c4a236a-d391-42c0-bf05-5cbfaa91503b" />

* **SERVER: 127.0.0.1#53(127.0.0.1) (UDP)** : cette information que me retourne le `dig www.woodytoys.lab` m'informe que la machine correspondant à www.woodytoys.lab est accessible qu'en local.

Le problème viens donc probablement de la configuration du SOA.


## Description du problème 


Sur la machine `SOA` dans le fichier `/etc/bind/named.conf` on peut voir que le fichier a été mal configuré. On peut voir que le **listen-on** est configuré à **127.0.0.1** qui est une adresse locale, ce qui veux dire que les autres machines du réseau ne peuvent pas se connecter au DNS : 


<img width="789" alt="image" src="https://github.com/user-attachments/assets/f1a07ff7-2f44-44df-b2bf-021102ba6c89" />


## Proposition de solution 

Pour régler le problème et permettre à toutes les machines du réseau de se connecter à `www.woodytoys.lab` il suffit de modifier le fichier `/etc/bind/named.conf` qui se trouve sur la machine `SOA` en utilisant la commande **nano named.conf** et de modifier **listen-on** : 

<img width="789" alt="image" src="https://github.com/user-attachments/assets/711043c2-3b57-471b-ae4b-baef9e89d35f" />

Il faut ensuite redémarrer la machine **SOA** et relancer `named` sur la machine pour que les modifications soient appliquées.

* Maintenant lorsque on fait un `ping www.woodytoys.lab` depuis la machine `direction` ça fonctionne : 

<img width="789" alt="image" src="https://github.com/user-attachments/assets/751ab238-4886-46f2-bec4-c46f469350ab" />


Et on peut aussi voir que les pings vers `www.google.com` fonctionnent encore : 

<img width="789" alt="image" src="https://github.com/user-attachments/assets/ff62c0f8-e021-4269-bf8e-079b0c5e4185" />




# **Situation 3**


## Identification du problème

* Lorsque je fais un `ping www.google.com` tout fonctionne correctement : 

<img width="802" alt="image" src="https://github.com/user-attachments/assets/0aa96e37-dd00-41bb-9776-370d793fec7d" />

Alors que lorsque je fais un `ping www.woodytoys.lab` ça ne fonctionne pas : 

<img width="802" alt="image" src="https://github.com/user-attachments/assets/c897e0f5-4eb2-41e1-85e4-8bf27cabf0a8" />

Comme dans la situation 2, le problème semble donc venir du réseau local.




## Collecte des symptômes

### Sur la machine 'direction'

* Voici une trace Wireshark d'un `ping www.woodytoys.lab` réalisé sur la machine `direction` : 

<img width="1346" alt="image" src="https://github.com/user-attachments/assets/87503863-8be4-4456-b17a-603fdc5eee89" />

On peut voir sur cette trace que la machine 192.168.0.2, qui est le **resolver**, renvois 'No such name'. Cela veux dire que le résolveur ne trouve pas le domaine `www.woodytoys.lab`. Cela est probablement dû à une mauvaise configuration du resolver.

* En faisant un `dig @192.168.0.2 www.woodytoys.lab` on peut également voir que il y a un problème avec le résolveur car il ne nous donne aucune adresse IP pour `www.woodytoys.lab` : 

<img width="1214" alt="image" src="https://github.com/user-attachments/assets/f2302da9-b02d-4c28-ac31-cc8bd6ec5922" />

On peut également voir que sur la trace Wireshark, en faisant un `dig @192.168.0.2 www.woodytoys.lab`, on retrouve des message de 'No such name'.

* Pour vérifier que le **SOA** n'est pas la source du problème, je vais faire un `dig @192.168.0.3 www.woodytoys.lab` donc on va passer par le **SOA** : 

<img width="1204" alt="image" src="https://github.com/user-attachments/assets/110a7ba8-34bc-48e0-9ee0-b201b546e43a" />

Cette trace nous indique donc bien qu'il n'y a aucun problème avec le SOA. On peu le voir également dans la trace si dessous, que aucune erreur n'a été générée au moment de la requête : 

<img width="1099" alt="image" src="https://github.com/user-attachments/assets/1b452b7b-56b8-41a9-8983-90a7d52e41f7" />


## Description du problème 


Sur la machine **resolver** dans le fichier `/etc/bind/named.conf` on peut voir que la configuration n'est pas correcte. La zone `www.woodytoys.lab` et la zone inverse '0.168.192.in-addr.arpa' ne sont pas configurées : 

<img width="787" alt="image" src="https://github.com/user-attachments/assets/441d7033-a7cb-4c3c-9917-9858fcb473da" />


## Proposition de solution 

Pour régler le problème il faut modifier le fichier `/etc/bind/named.conf` qui se trouve sur la machine `resolver` en utilisant la commande **nano named.conf** et y ajouter les 2 zone manquantes : 


<img width="750" alt="image" src="https://github.com/user-attachments/assets/147e3bc5-a0d0-47d2-99c4-554e02e82bf1" />

Il faut ensuite redémarrer la machine **resolver** et relancer `named` sur la machine pour que les modifications soient appliquées.

Pour vérifier que tout fonctionne bien, je vais faire un `ping www.woodytoys.lab` sur la machine 'direction' et on peut voir que tout fonctionne bien : 

<img width="725" alt="image" src="https://github.com/user-attachments/assets/a7fb314b-3ffe-4752-97f5-abcd519691f2" />

