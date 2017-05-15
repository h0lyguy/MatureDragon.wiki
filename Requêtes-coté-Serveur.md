# Requêtes coté Serveur 

Le serveur et le client peuvent communiquer au moyen de requêtes. Ici nous allons les répertorier et indiquer leurs fonctionnement coté serveu.

## Application d'une règle
Cette requête permet au client de demander au serveur d'appliquer une règle sur une expression de la formule courante. Le client doit spécifier l'id de la session de jeu, l'id de l'expression et l'id de la règle. Une fois les test usuels fait on demande au backend d'appliquer la règle sur l'expression et de l'intégrer a la formule courante.
[Ici](https://github.com/huacayacauh/LatexDragon/wiki/Fonctionnement-du-noyau-:-application-d'une-r%C3%A8gle) on peut trouver l'explication de l'application d'une règle.

## Création d'une règle
La création d'une règle ce fait a partir de l'historique des transformations de la formule. Le client fournis l'id de la session de jeu ainsi que 2 indice. Les deux sont les indices de formule dans l'historique. La formule obtenue avec le premier indice corespond au model d'entrée de la règle et la deuxième formule au model de sortie de la règle.

## Liste des formules jouables
Cette requête

## Fermeture d'une Session de jeu

## Etat du jeu

## Liste des règles

## Statut du serveur

## Reprise d'une session de jeu

## Début d'une session de jeu