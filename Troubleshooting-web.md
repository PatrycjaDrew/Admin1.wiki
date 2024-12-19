---

**Patrycja Drewnowska** 2TM1

18/12/2024

---

# Situation 1

## Identification du problème

Tout d'abord lorsque je fais un **links** sur la machine 'direction' de la page `www.woodytoys.lab`, on peut voir que le contenu de la page s'affiche correctement  :

<img width="481" alt="image" src="https://github.com/user-attachments/assets/1b155477-82fa-4bd8-802b-6bd240b28193" />
<img width="809" alt="image" src="https://github.com/user-attachments/assets/d70a6caa-e97c-4cce-815d-5159c80b68a8" />


Mais lorsque je fais un **links** de la page `blog.woodytoys.lab`, j'ai le même résultat, je reçois le contenu de la page `www.woodytoys.lab`, ce qui n'est pas normal:

<img width="491" alt="image" src="https://github.com/user-attachments/assets/762da5cc-b6f4-496e-8215-fe52f759c935" />

<img width="835" alt="image" src="https://github.com/user-attachments/assets/d206db43-d892-40bc-8ef0-121ead87d3c3" />




## Collecte des symptômes

### Sur la machine 'direction':

* Lorsque je fais un `links http://blog.woodytoys.lab` sur la machine 'direction' et que je capture une trace wireshark, j'obtiens ça : 

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/d5d3bcc3-9fcc-449b-8da7-5778a4c29fa2" />

On peut voir qu'il n'y a aucun problème à première vue, tous se déroule bien. Mais en regardant plus profondément on peut voir ça : 

<img width="1111" alt="image" src="https://github.com/user-attachments/assets/059f4b4d-83e6-4dc9-b43b-f6177d18217c" />

On peut donc voir que lorsqu'on demande la page `blog.woodytoys.lab` on reçois la page html de `www.woodytoys.lab`.

Le problème doit donc probablement venir de la machine '**www**' et d'une mauvaise configuration de `blog.woodytoys.lab`.



### Sur la machine 'www':

Lorsque maintenant je fais un `apache2ctl -S` pour vérifier la configuration on peut voir que `www.woodytoys.lab` et `blog.woodytoys.lab` ont été configuré pour écouter sur des ports différents. L'un écoute sur le port 80 tandis que l'autre écoute sur le port 8000.

<img width="1097" alt="image" src="https://github.com/user-attachments/assets/828d0f25-0ed1-41c6-b0c4-b1f841d4d48b" />



## Description du problème 

* Pour vérifier que le problème viens bien d'une mauvaise configuration des ports, je vais faire un links de `blog.woodytoys.lab` en précisant que je veux passer par le port 8000 : 

<img width="543" alt="image" src="https://github.com/user-attachments/assets/b4d69620-5249-4496-8839-8b4233b59037" />

<img width="812" alt="image" src="https://github.com/user-attachments/assets/994dbad3-4f94-48fb-a628-2c84c340ecd5" />

On peut voir que lorsque je précise le numéro de port 8000, la bonne page est chargée.




## Proposition de solution 


Pour résoudre ce problème et faire en sorte que la page `blog.woodytoys.lab` revoie à la bonne page html il suffit de se rendre dans le fichier `/etc/apache2/sites-available/blog-woodytoys-lab.conf` qui se trouve sur la machine '**www**', et voici ce que vous allez y voir : 

<img width="812" alt="image" src="https://github.com/user-attachments/assets/a2b57272-192e-480e-8fe3-55118b1d1942" />

Il faut maintenant changer **<VirtualHost *:8000>** en **<VirtualHost *:80>** : 

<img width="812" alt="image" src="https://github.com/user-attachments/assets/ae271b0d-35bd-4329-89a5-f44e4f5f9672" />

Il faut ensuite redémarrer la machine **www** et relancer le service **apache** sur la machine pour que les modifications soient appliquées.




* Pour vérifier que nos 2 pages web sont chargées correctement on va refaire d'abord un `links http://blog.woodytoys.lab` : 

<img width="498" alt="image" src="https://github.com/user-attachments/assets/3db314fb-3697-4141-8615-10ded79fec03" />


On peut voir que c'est bien la bonne page qui est affichée : 

<img width="812" alt="image" src="https://github.com/user-attachments/assets/0c5bb6f8-b798-4bfc-bc00-ccee7ffc0c1b" />



* Pour vérifier également que la page `www.woodytoys.lab` s'affiche toujours correctement on va refaire un `links http://www.woodytoys.lab` et voici ce qu'on obtient : 

<img width="486" alt="image" src="https://github.com/user-attachments/assets/35a0e972-950e-4a31-829e-d00f0c8b4689" />


<img width="812" alt="image" src="https://github.com/user-attachments/assets/11bc9a2e-1769-4e4c-be1c-727d41e062a8" />

Tout fonctionne correctement maintenant.


# Situation 2

## Identification du problème

