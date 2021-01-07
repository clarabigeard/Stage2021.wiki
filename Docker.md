# Découverte de Docker

C'est une plateforme logiciel, en partie en open-source, qui permet de créer, déployer et gérer des applications dans des **conteneurs** sur un seul et même système d'exploitation.

## Conteneur

D'abord étant une image de **conteneur** dans la plateforme logiciel, donc un fichier immuable et ayant une taille très faible, une fois exécutée l'image devient un **conteneur**

![Etapes pour faire un conteneur](https://neilkillen.files.wordpress.com/2020/03/dockerfiletocontainer.png)

Un **conteneur** est un processus logiciel indépendant et léger qui permet d'exécuter les applications qu'il contient à partir du système d'exploitation de la machine hôte (la machine qui contient tous les conteneurs.

On peut le comparer à une VM (Virtual Machine ou Machine Virtuelle, en français). 
La VM est une matérialisation d'un ordinateur/matériel (système d'exploitation, applications ...)
Les **conteneurs** virtualise le système d'exploitation et non le matériel.

![Docker VS VM](https://www.docker.com/sites/default/files/d8/2018-11/docker-containerized-and-vm-transparent-bg.png)

## Volumes
Il faut savoir que les données d'un conteneur sont éphémères.
Une image de conteneur se compose de plusieurs calques, appelés **layers**, en lecture seul. Lors du lancement d'une image, Docker va ajouter un **layer** au dessus des autres déjà existants, le **layer** en lecture-écriture.

On appel ce système le Union File System.

![Union File System](https://docs.docker.com/storage/storagedriver/images/container-layers.jpg)

Ainsi, alors que vous allez intéragir avec vos fichier, Docker va lui toucher seulement au **layer** en lecture-écriture et ne pas toucher aux autres, donc ne pas faire les modifications faîtes sur l'image du conteneur. Lors de la suppression du conteneur, le **layer** lecture-écriture l'est aussi et les modifications avec.

Pour palier à ce problème Docker a mis en place le concepte de **volume**.
Se sont des fichiers externes à l'Union File System, mais dans le conteneur. Ainsi quand un conteneur est arrêter, le volume reste intacte.

## Registry
Les **repository**, en français référentiels, sont des partages d'image de conteneur, que l'on peut retrouver sur Docker Hub, une application de registre (ou registry en anglais). Avec un compte, vous pouvez avoir accès à tous les repository mis à disposition par d'autres utilisateurs de Docker, sur la plateforme. 

Cela permet le partage d'image avec la communauté Docker, ou avec ses clients/collaborateurs grâce au contrôle du statut du repository (publique, donc accessible à tous, ou privé et accessible seulement par soi-même et les collaborateurs désignés par soi).

Il existe une alternative plus poussée, côté serveur, la registry Docker. Comme pour Docker Hub on peut intéragire avec le registre avec les commandes **push** et **pull** de Docker, mais au niveau de la maintenance elle demande plus de connaissances et de soins. Donc utilisé dans des cadres plus professionnels, projets, réseaux isolés et autres.

## Docker compose
Docker Compose est un outil qui permet de gérer plusieurs conteneurs en une seule commande au lieu de plusieurs pour chaque conteneurs à faire (build, run).
Dans un fichier **yaml**, appelé *docker-compose.yaml* on peut retrouver toutes les informations que l'on met normalement dans la commande **docker run* et ainsi avec la commande **docker-compose up** on pourra lancer tous les conteneurs spéciés dans le fichier.


## Avantages
En terme d'avantages on peut parler :
* *Du poids* : Ne demandant pas la mise en place d'un second OS (au contraire d'une VM) et composé d'image de **conteneur** qui seront ensuite lancés, l'ensemble des conteneurs prends beaucoup moins de place qu'une VM en elle même. On peut ainsi gérer plus d'applications.
* *De la vitesse de lancement* : Toujours avec le fait de ne pas imposer de second OS, le lancement se fait donc beaucoup plus rapidement.
* *De la réduction de consomation* : Ne prenant pas en compte la virtualisation, Docker permet de réduire la consommation de RAM.
* *Du partage* : A partir de Docker Hub, un registre commun aux utilisateurs de Docker, on peut récupérer d'autres images de conteneurs qui ont été partagé.


## Inconvénients
Pour les inconvénients on a :
* *portabilité entre différents serveurs* : Les Machines Virtuelles, bien que plus imposante avec leur second OS permette de continuer à travailler sur le même type de serveur (Lynux, Microsoft ...), mais avec un conteneur utilisant l'OS d'une machine hôte de Linux, passé sur Microsoft ne sera pas aussi simple.
*  *en terme de sécurité* : Les logiciels de cybersécurité n'inspecte, en général, pas les données dans les contenaires, plus propice donc aux attaques de malwares. Mais aussi du fait qu'ils partage tous le même OS, un problème (attaque, faille ou autre) à ce niveau pourrait compromettre tous les **conteneurs**.

## Docker n'est pas seul

Cependant, Docker n'est pas la seule plateforme logiciel de **contenaire**, elle est la plus utilisée, mais il existe des concurrents tel que CoreOS rkt ou aussi Canonical LXD et d'autres.