# Project ListShowTime

## Description
Notre projet est un site regroupant plusieurs animés, films et série différents où l'utilisateur peut se créer un compte pour les ajouter à la Wishlist et les noter (Note/10). Un compte admin existe aussi, il va s'occuper d'ajouter les dernières nouveautés grâce à un formulaire depuis le back office.

## Features
test
### Useful Stuff
- PHP 5.5
- Symfony 5.4
- Twig 2.12
- Bootstrap 5

### Server Stuff
- Apache
- MySQL
- PHP 8.0.13
- Git
- Composer


## Database Access

| Key  | Value |
| ------------- | ------------- |
| Database Name  | phpmyadmin  |
| Database User  | root  |
| Database Password  | root  |
| Database Host  | localhost / 127.0.0.1  |


## Explication outils

### Trello

#### Avantage 

- Intuitif
- Plusieurs modèle pour tout type d'entreprise 
- Possibilité de le lié a de nombreux logiciel
- Api très fourni et lié a beaucoup d'autre logiciel
- Possibilité de mettre tout type de fichier l'application détecte le type
- Capacité de créer différents espaces de travail (systeme d'organisation très pratique)
- Toutes les interactions sont très fluides (pas besoin de refresh la page à cause de potentiel bug)
- Possibilité de personnalisé (etiquette / background de ticket) pour si retrouvé plus facilement

#### Inconvénient

- Pour aller plus loin, payant (paiement par tableau et nombre de personne sur le tableau donc ça revient à très cher)
- Pas de système d'id (sauf si on fait un script pour le généré dans le ticket)

### Explication partie git

#### Shéma

- Branche principal -> **main**
- Branche de développement -> **develop**

- Branche premier exercice (2 commit par personne) -> **feature/dev_nom**

Toutes les autres branche (crée depuis develop) -> **feature/nom**

Chaque branche va correspondre a une card trello. Tout ce qui est noté sur la card va être fait sur la branch a qui elle est lié dès que le développement est finis et que tout est fonctionnel, la branche est merge sur **develop**

A chaque nouvelle version **develop** va être merge sur **main**

#### Version

Une version est composé de deux nombres : 
- Celui avant la virgule qu'on va appeler **major**
- Celui après la virgule qu'on va appeler **minor**

Le **major** (0.x / 1.x etc..) va être incrémenté par rapport à la refonte totale du site que ce soit dans le fonctionnement ou le css. Le site étant actuellement développé uniquement sans css est en version **0.x** quand le site aura tout son css il passera en **1.x**

Le **minor** (x.1 / x.2 / x.3) va être incrémenté en fonction du code pure et des push fait, c'est à dire que si on prends le début de notre projet:
1. implémentation de la base de donnée au premier push sur develop on sera en **x.1**, dans le cas ou on viendrais faire des petits correctif qui ne sont pas des modification concretes (par exemple correction css ou correction test) la version passera en **x.x1**
2. ajout d'une page de connexion -> **v.x.2** (en immaginant que c'est le deuxième truc ajouté sur le site)

## Exercice

### Pull Request

Le pull request est un pull qu'on fait sur une branche qui consisté à notifier les autres développeur pour qu'ils vérifient le pull avant un merge vers une branche plus principal (develop / master). Ainsi dès que le pull request est complété, la branche sera merge vers une autre

### Git Action

Le git action du nom de Deploy a été partiellement mis avec comme comme serveur de destination un serveur Heroku

## Patchnote

### Version 0.1
- Création dans get / set + fichier migrations pour la table User
- Création dans get / set + fichier migrations pour la table Media
- Création dans get / set + fichier migrations pour la table ListUSer

## Contributors : 
- SCHWALLER Nadia
- STRYUS Wivin
- CHAUDHRY Sofia