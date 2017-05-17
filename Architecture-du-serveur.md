# Architecture du serveur

Le serveur ce compose de 5 module dont deux fortement lié.

## Model
Le package model contient le « backend » du serveur c’est à dire le système de gestion d’équation.
Ce système permet de représenter en mémoire une équation et d’appliquer sur celles- ci des règle de réécriture définis par l’utilisateur. Vous trouverez plus d’information sur le sytème d’équation et sur l’application de règles saisie par l’utilisateur [ici](https://github.com/huacayacauh/LatexDragon/wiki/Fonctionnement-du-projet).

## LatexParser
Ce module permet au serveur de générer des objet graphique a partir des expressions générer avec le module Model. Ce package à été générer avec javacc. 

## RuleParser
Le RuleParser permet de lire des expressions a partir de fichier de configuration généralement situé dans config/. Il est donc utilisé dans la lecture de formule jouable ou bien dans la génération des règles de réécriture. Plus d’information!!!!lien !!!!!!!! ici.

## GenerateRuleParser
Ce package permet de créer la grammaire du rule parser. Cette grammaire sera utilisé pour générer le package RuleParser.

## Api
Le serveur dispose d'un système de sessions représentant chaque partie en cours et donc permet aussi a plusieurs clients de se connecter au serveur en même temps et chacun disposant d'une partie indépendante.

Le centre de ce module est la classe `Data` qui s'occupe de la gestion des sessions.
Ensuite les classes `ApplyRule`, `GameState`, `CreateTheorem`, `FormulaList`, `RulesList`, `ServerStatus`, `Resume` et `Start` contiennent les méthodes s'occupant de réceptionner les requêtes du client et les traiter (pour plus d'info sur les [requêtes](https://github.com/huacayacauh/LatexDragon/wiki/Requ%C3%AAtes-cot%C3%A9-Serveur)).


![Architecture du Serveur](https://drive.google.com/uc?export=view&id=0BwI3BqLCkW55azhqVHBOYXZxM2c)
