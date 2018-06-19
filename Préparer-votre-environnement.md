## Télécharger TOSLE 

Pour nous aider dans l'évolution du CMS TOSLE, il vous suffira simplement d'exécuter la commande :

`git clone --recurse-submodules https://github.com/TOSLE/TOSLE-collaborators.git`

Il est autoriser de télécharger la source du CMS et d'apporter vos propres modifications, sans pour autant contribuer à l'évolution de ce projet, mais il vous sera interdit de générer du profit à travers notre CMS et vos modifications, sans nous avoir préalablement consulté.

Pour télécharger notre CMS, il vous suffit de cliquer sur le lien suivant :

`https://github.com/TOSLE/TOSLE-collaborators/archive/master.zip`


***

## Après avoir récupéré les sources

Avec votre console, placez vous à la racine du CMS et exécuter la commande suivante : 

`npm install`

## Utilisation avec WAMP

Si vous utilisez WAMP, il vous sera probablement nécessaire de configurer votre fichier **.htaccess**. 

Vous devrez le configurer de tel sorte à faire apparaître le répertoire où se trouve le CMS depuis **www**.

### Exemple 

Si mon répertoire de travail se trouve dans *www/CMS/TOSLE*, alors la ligne du **RewriteBase** dans votre fichier  **.htaccess** devra ressembler à : 
> RewriteBase /CMS/TOSLE/

## Utilisation avec Docker

### Le script TOSLE

Notre script vous permet de lancer rapidement DOCKER et d'obtenir quelques commandes faites par celui-ci. Notre script vous permettra de : 
* lancer le serveur
* l'arrêter 
* voir les containers en cours d'exécution

Pour lancer le serveur : 
> ./scriptMenu.sh
> docker
> run

Pour l'arrêter
> ./scriptMenu.sh
> docker
> stop

### Utilisation de base

A l'édition de ce wiki et si celui-ci n'est pas modifié, le fichier *docker-compose.yml* se trouve dans le répertoire : 
> Docker/build

Il vous suffira par la suite d'exécuter la commande pour lancer le serveur comme : 
> docker-compose up 
> docker-compose up -d

**-d** vous permet de lancer le serveur en arrière plan.

## Réaliser des modifications en SCSS

Si node-sass n'est pas installer, il faudra d'abord faire : 
> npm install node-sass

Puis à la racine du CMS, lancer la commande : 
> npm run watch

Ainsi, lors d'une modification sur l'un de nos SCSS entrainera la modification automatique de SASS dans le répertoire CSS.