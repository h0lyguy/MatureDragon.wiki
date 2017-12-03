# Le futur de LatexDragon
Une liste de futur idée pour le projet ou de fonctionnalité à implémenter.
## Général
* Arborescence d'histoires et non pas une timeline, utile notamment pour les théories equationnelles (les équivalences).
* Laisser l'utilisateur cliquer sur une variable et écrire l'expression par laquelle elle doit être substituée.
* Drag'n drop, pour désambiguer si x+y=z devient x=z-y ou y=z-x ?

## Serveur
* Remplacer le backend actuel par un backend utilisant [TOM](http://tom.loria.fr/wiki/index.php5/Main_Page)
* Les parenthèses ne sont là que pour l'affichage, priorité sur opérateurs. Les parenthèses sont actuellement considérées comme des opérateurs binaires. Il faudrait les considérer comme des opérateur primaires, voir les enlever de l'arbre et ne les afficher seulement une fois que l'on met l'arbre à plat. ( C'est à dire parenthesage effectué au niveau du Parser )
* Avoir des règles-algorithmes, par exemple "a_constante*b_constante->#mult(a,b)" ou mult(.,.) est une fonction java.
* Sauvegarde des parties côté serveur. ( Le client possède déja une sauvegarde locale stockée dans un fichier JSON ) 


