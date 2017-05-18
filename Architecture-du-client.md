# Architecture du client

### Architecture d'électron
Le client utilise le framework [electron](https://electron.atom.io). Electron étant basé sur chromium utilise une architecture similaire, càd que l'application est contrôlée par un processus principal et que chacune des fenêtre de l'application est son propre processus. Ci-dessous est un schéma qui explique de façon basique l'architecture d'electron, pour plus d'information sur le fonctionnement d'electron et les fonctionnalité des processus référez-vous à la [documentation d'electron](https://electron.atom.io/docs/)

![electron](https://drive.google.com/uc?export=view&id=0BwI3BqLCkW55OThKWlUwYTd5R2s)

### Fonctionnement général

Le client utilisant electron est en plusieurs proceessus, le processus main est gérer par le fichier main.js (défini dans package.json), ce processus est responsable de créer les fenêtres de l'application et aussi de communiquer avec les autres processus utilisant ipc, il contient donc quelques fonction pour créer des fenêtres et principalement des event listener.


La fenêtre principal de l'application est est gérer par index.html qui contient le squelette de la page càd le menu, les boutons de contrôle de l'application et d'autres éléments gadget. Le contenu de la page est contenu dans les fichier html du dossier /html.


L'Application marche utilisant un système "d'onglets", chaque onglet est composé d'un fichier html présent dans le dossier /html et éventuellement d'un fichier js dans /js/handlers qui est sous la forme d'un module CommonJS contenant toutes les fonctions qui gère les fonctionnalités de la page.
Ces onglets/pages sont chargé grâce à la fonction application.requestHtml() qui envoie une requête pour récupérer le fichier html.
Une fois la requête complète la fonction application.loadHtml() append le fichier html à l’élément `<div class=”main”>` du fichier index.html et appelle la fonction responsable d'initialiser le handler du fichier html pour mettre en place tous les events handlers. L'handler n'est pas obligatoire, un onglet peut ne pas avoir d'handler.

![onglets](https://drive.google.com/uc?export=view&id=)

A l'heure actuel l'application dispose de 6 "onglets":
* L'onglet 'HOME' est la page d'accueil de l'application et est l'onglet charger au démarrage de l'app.
* L'onglet 'HELP' est la page d'aide, cette page explique le fonctionnement de l'application.
* L'onglet 'SETTINGS' est la page qui permet de changer les différents paramètres de l'application.
* L'onglet 'GAME' est la page de jeu de l'application, c'est dans cette onglet que ce déroule une ou plusieurs parties.
* L'onglet 'GAMEMODE' permet de sélectionner le type de partie que l'on veut lors de la création d'une partie.
* L'onglet 'GAMERULESET' permet de sélectionner le type de règles de la partie et la formule avec laquelle on souhaite jouer.

> Le client utilisant electron est divisé en 2 processus, le processus main et le/les processus renderer (chaque fenêtre est un processus renderer différent).
> Le processus main et gérer par main.js il est principalement responsable de créer les fenêtre de l'application.
> Les processus renderer sont quand a eux responsable du fonctionnement de l'application.

> Le client est composé d'une fenêtre gérant la majorité de l'application, la deuxième fenêtre est utilisé seulement pour l'affichage de la documentation.


> La fenêtre principal est composé d'index.html qui contient seulement le header de la page. Le contenu du reste de l'app est contenu dans 3 fichiers HTML (game.html, settings.html, help.html) qui ont chacun un rôle différents qui sont comme différents onglets qui compose l'application (appelé "tab" dans la documentation). Le fichier index.html contient une balise `<div>` de classe `main` dans laquelle est chargé le contenu du fichier HTML correspondant à "l'onglet" en cours d'utilisation.
> A chaque fois qu'on change d'onglet on charge le fichier html correspondant. L'objet Application (Application.js) s'occupe de gérer l'application et entre autre le chargement des onglets.

> Chaque onglet est ensuite gérer par un script différent.
> * L'onglet GAME est gérer par GameHandler.js (qui s'occupe de MouseClickHandler et DragNDropHandler).
> * L'onglet SETTINGS est gérer par SettingsHandler.js.
> * Les onglet HELP et DOC ne sont gérer par aucun script car ils n'ont pas de fonctionnalité spécifique ils affichent juste le contenu d'un fichier HTML. (l'onglet DOC à sa propre fenêtre et n'est donc pas chargé dans la fenêtre principal).

### L'objet Application

L'objet application s'occupe de gérer le bon fonctionnement de l'application, c'est en quelque sorte le noyau de l’application. Il s'occupe de gérer l'état des onglets, charger les onglets, appliquer les script nécessaire au bon fonctionnement de l'onglet. Application s'occupe aussi de la communication avec le processus principal pour l'ouverture de nouvelles fenêtres (principalement la fenêtre DOC).

### L'objet Request

L'objet Request est indispensable au fonctionnement de l'application, cet objet est un wraper de la fonction `$.ajax()` de jQuery qui est elle même un wraper de l'objet `XMLHttpRequest`. Cet objet permet l'envoie de requêtes asynchrone et est utiliser pour communiquer avec le serveur, mais aussi pour charger les onglets (On peut aussi utiliser le module 'fs' pour ce cas là).

Toutes les requêtes sont défini dans le fichier EnumHelper.js sous la forme d'un tableau global permettant la création de requêtes rapidement avec la fonction `Request.buildRequest()`.

**PS:** Pour plus d'information sur le fonctionnement des scripts se référer à la documentation.