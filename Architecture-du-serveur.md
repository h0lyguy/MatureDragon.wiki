# Architecture du serveur

Le serveur ce compose de 5 module dont deux fortement lié.

## Model
Le package model contient le « backend » du serveur c’est à dire le système de gestion d’équation.
Ce système permet de représenter en mémoire une équation et d’appliquer sur celles- ci des règle de réécriture définis par l’utilisateur. Vous trouverez plus d’information sur le sytème d’équation !!!!!!!!lien !!!!!!!! ici et sur l’application de règles saisie par l’utilisateur!!!!!!!lien !!!!!! ici.

## LatexParser
Ce module permet au serveur de générer des objet graphique a partir des expressions générer avec le module Model. Ce package à été générer avec javacc. 

## RuleParser
Le RuleParser permet de lire des expressions a partir de fichier de configuration généralement situé dans config/. Il est donc utilisé dans la lecture de formule jouable ou bien dans la génération des règles de réécriture. Plus d’information!!!!lien !!!!!!!! ici.

Le serveur dispose d'un système de sessions représentant chaque partie en cours et donc permet aussi a plusieurs clients de se connecter au serveur en même temps et chacun disposant d'une partie indépendante.

Le centre du serveur est la classe `Data` qui s'occupe de la gestion des sessions.
Ensuite les classes `Communication`, `GameOver`, `GameState` et `Start` contiennent les méthodes s'occupant de réceptionner les requêtes du client et les traiter.

Le fonctionnement du jeu est gérer principalement par 2 entités indépendante, latexParser et ruleParser.
LatexParser génère les expressions graphique (Latex + les règles applicable). RuleParser quand à lui s'occupe de lire le fichier de règle (config/rules.cfg). Actuellement toutes les sessions dispose des mêmes config, mais dans le futur on pourrais imaginé avoir des règle différente pour chaque partie.

Pour plus d'information sur le fonctionnement du backend se référer au wiki de [Kraken-Free-Dragon](https://github.com/pja35/Kraken-Free-Dragon/wiki).

![Architecture du Serveur](https://drive.google.com/uc?export=view&id=0BwI3BqLCkW55azhqVHBOYXZxM2c)
