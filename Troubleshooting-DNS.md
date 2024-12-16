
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

* Lorsque j'essaie de faire un ping vers `google.com` depuis `direction` et depuis `atelier` tous fonctionne correctement : 

<img width="856" alt="image" src="https://github.com/user-attachments/assets/ede2ecc3-2070-4eec-960d-608eeab5444d" />

Par contre lorsque je fais un ping vers `www.woodytoys.lab` cela ne fonctionne pas : 

<img width="856" alt="image" src="https://github.com/user-attachments/assets/6ad80b51-4850-422b-8b3c-644743175039" />

* Lorsque je fais un `dig www.woodytoys.lab`, le résultat de la commande m'indique que `www.woodytoys.lab` n'existe pas : 

<img width="1004" alt="image" src="https://github.com/user-attachments/assets/5a8e06a1-7d72-4f3a-be78-d782e1c06998" />

* Lorsque je fais un dig en passant par le `SOA`, je remarque des messages de `connection refusée` : 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/72d41b13-88a3-4b7b-9e40-ad45c4fde8db" />




## Collecte des symptômes


Sur la machine SOA, avec la commande `netstat -nltpu` nous permet de voir que le serveur DNS écoute uniquement sur l'adresse `127.0.0.1` c'est à dire lui même. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/217e7ac7-5f8f-4696-b68a-3b0c78b666e5" />



## Description du problème 


Dans le SOA, dans le fichier `/etc/bind/named.conf` on peut voir que la configuration pour le `listen-on` a mal été configuré. Le listen-on est ici configuré pour n'écouter que l'adresse 127.0.0.1 et ne permet à aucune autre machine du réseau à se connecter au DNS.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/5f852060-f613-4025-a763-d145a92318e5" />


## Proposition de solution 


Pour résoudre ce problème, il faut se rendre sur la machine `SOA` dans le fichier `/etc/bind/named.conf` et mettre le **listen-on** à : 

* **listen-on { any; };**

Il faut ensuite redémarrer la machine **SOA** et relancer `named` sur la machine pour que les modifications soient appliquées.


