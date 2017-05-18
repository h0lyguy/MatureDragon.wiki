# Explication des fonctionnalités

Nous allons ici expliquer comment certaine fonctionnalités du client marche plus en détails, pas toutes les fonctionnalités seront expliqué, seulement les plus importantes.

### GameState
Le module/class `GameState` s'occupe de gérer les parties côté client. Une partie est défini par un objet `Game` (GameState.js), cet objet game contient toutes les informations d'une partie.

Un objet `GameState` lui contient un tableau de `Game` représentant toutes les parties en cours, un entier `currentGame` qui représente l'indice dans le tableau de la partie en cours, un entier `maxGame` réprésentant le nombre maximum de partie et une variable `inCreation` de type `Game` qui représente une partie qui est en création et qui sera ajouté au tableau principal une fois sa création finie.

Une partie est considérer complète une fois que certain de ces champs sont compléter.

Ces parties sont stocker dans le fichier `config/gamestate.json`.

L'objet `Application` contient un objet `GameState` représentant toutes les parties en cours de l'application. Lors du démarrage de l'application cet objet vaux `null` et l'application lance une synchronisation, seulement à la fin de cette synchronisation l'objet `GameState` est initialisé.

L'objet `GameState` est initialisé par la fonction `initGameState()` qui va créer un nouvelle objet GameState et lire le fichier `config/gamestate.json` pour remplir le tableau de parties.

### Synchronisation
Les parties étant stocké à la fois sur le client et sur le serveur, on a besoin d'un système pour synchroniser les 2.

Le système de synchronisation est gérer par le module `synchronize` (synchronize.js), l'application va sauvegarder les l'objet GameState dans le fichier `config/gamestate.json` puis créer une tache de fond qui s'occupe de gérer la synchronisation, pendant cette synchronisation l'objet `GameState` de `Application` vaux `null`.

Le module `synchronize` va lire le fichier `config/gamestate.json` puis pour chaque partie trouver dans le fichier, va envoyé une requête au serveur lui demandant si cette partie existe bien, si le serveur répond positivement, la partie est sauvegarder sinon elle est supprimer, une fois les requêtes fini le module va sauvegarder les partie synchronisé dans le fichier `config/gamestate.json` et envoyer un événement `synchronization-done` au processus principal pour signaler que la synchronisation est fini et un événement `boom` pour signaler au processus principal que cette tache de fond à fini son travail et qu'elle peut être détruite.

Une fois que le processus principal à reçu l'évènement `synchronization-done` il va envoyer un évènement `synchronization-done` à la fenêtre principal qui va ré-initialiser l'objet `GameState` de `Application`.

![syncrhonisation](https://drive.google.com/uc?export=view&id=)

### Settings
Le module/class `Settings` gère les paramètres de l'application, les paramètres peuvent être changer dans "l'onglet" 'SETTINGS'

### Tooltip

### ServerStatus

### Background process