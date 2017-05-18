# Explication des fonctionnalités

Nous allons ici expliquer comment certaine fonctionnalités du client marche plus en détails, pas toutes les fonctionnalités seront expliqué, seulement les plus importantes.

### GameState
Le module/class `GameState` s'occupe de gérer les parties côté client. Une partie est défini par un objet `Game` (GameState.js), cet objet game contient toutes les informations d'une partie. Un objet `GameState` lui contient un tableau de `Game` représentant toutes les parties en cours, un entier `currentGame` qui représente l'indice dans le tableau de la partie en cours, un entier `maxGame` réprésentant le nombre maximum de partie et une variable `inCreation` de type `Game` qui représente une partie qui est en création et qui sera ajouté au tableau principal une fois sa création finie.
Une partie est considérer complète une fois que certain de ces champs sont compléter.
Ces parties sont stocker dans le fichier `config/gamestate.json`.
L'objet `Application` contient un objet `GameState` représentant toutes les parties en cours de l'application. Lors du démarrage de l'application cet objet vaux `null` et l'application lance une synchronisation, seulement à la fin de cette synchronisation l'objet `GameState` est initialisé.

### Synchronisation
Les parties étant stocké à la fois sur le client et sur le serveur, on a besoin d'un système pour synchroniser les 2.
Le système de synchronisation est gérer par le module `synchronize` (synchronize.js), l'application créer une tache de fond qui s'occupe de gérer la synchronisation, pendant cette synchronisation l'objet `GameState` de `Application` vaux `null`

### Settings

### Tooltip

### ServerStatus

### Background process