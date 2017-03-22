# Architecture client/serveur

Le client communique avec le serveur grâce a des requêtes. Ces requêtes sont des requêtes http GET. Le serveur reçoit ces requêtes et renvoie un objet JSON au client, une fois que le client à reçu la réponse elle est traité.



Un exemple de communication entre le client et le serveur serais un bouton dans le client qui une fois cliqué appelle la fonction envoieRequete() cette fonction créer la requête pour et l'envoie au serveur sur L’URL `http://localhost:8080/LibreDragon/api/test`.
Le serveur lui dispose d'une méthode s'occupant des requêtes de type GET pour cette URL spécifique. Cette méthode traite la requête et renvoie un objet JSON sous forme d'une chaîne de caractère.
Le client reçoit donc la réponse du serveur, la réponse est traité par la fonction reponseDuServeur() qui récupère la chaîne de caractère, la transforme en objet JSON et fait quelque chose avec.

PS: ces fonctions n’existent pas c'est juste un exemple pour illustrer comment fonctionne la communication entre le client et le serveur.

![JSON](https://drive.google.com/uc?export=view&id=0BwI3BqLCkW55ZUYyOTZvOTlwWDA)

![Communication](https://drive.google.com/uc?export=view&id=0BwI3BqLCkW55ZDI1UnhWWGphNDg)

# Architecture client

### Fonctionnement général

Le client utilisant electron est divisé en 2 processus, le processus main et le/les processus renderer (chaque fenêtre est un processus renderer différent).
Le processus main et gérer par main.js il est principalement responsable de créer les fenêtre de l'application.
Les processus renderer sont quand a eux responsable du fonctionnement de l'application.

Le client est composé d'une fenêtre gérant la majorité de l'application, la deuxième fenêtre est utilisé seulement pour l'affichage de la documentation.


La fenêtre principal est composé d'index.html qui contient seulement le header de la page. Le contenu du reste de l'app est contenu dans 3 fichiers HTML (game.html, settings.html, help.html) qui ont chacun un rôle différents qui sont comme différents onglets qui compose l'application (appelé "tab" dans la documentation). Le fichier index.html contient une balise `<div>` de classe `main` dans laquelle est chargé le contenu du fichier HTML correspondant à "l'onglet" en cours d'utilisation.
A chaque fois qu'on change d'onglet on charge le fichier html correspondant. L'objet Application (Application.js) s'occupe de gérer l'application et entre autre le chargement des onglets.

Chaque onglet est ensuite gérer par un script différent.
* L'onglet GAME est gérer par GameHandler.js (qui s'occupe de MouseClickHandler et DragNDropHandler).
* L'onglet SETTINGS est gérer par SettingsHandler.js.
* Les onglet HELP et DOC ne sont gérer par aucun script car ils n'ont pas de fonctionnalité spécifique ils affichent juste le contenu d'un fichier HTML. (l'onglet DOC à sa propre fenêtre et n'est donc pas chargé dans la fenêtre principal).

### L'objet Application

L'objet application s'occupe de gérer le bon fonctionnement de l'application, c'est en quelque sorte le noyau de l’application. Il s'occupe de gérer l'état des onglets, charger les onglets, appliquer les script nécessaire au bon fonctionnement de l'onglet. Application s'occupe aussi de la communication avec le processus principal pour l'ouverture de nouvelles fenêtres (principalement la fenêtre DOC).

### L'objet Request

L'objet Request est indispensable au fonctionnement de l'application, cet objet est un wraper de la fonction `$.ajax()` de jQuery qui est elle même un wraper de l'objet `XMLHttpRequest`. Cet objet permet l'envoie de requêtes asynchrone et est utiliser pour communiquer avec le serveur, mais aussi pour charger les onglets (On peut aussi utiliser le module 'fs' pour ce cas là).

Toutes les requêtes sont défini dans le fichier EnumHelper.js sous la forme d'un tableau global permettant la création de requêtes rapidement avec la fonction `Request.buildRequest()`.

**PS:** Pour plus d'information sur le fonctionnement des scripts se référer à la documentation.

# Architecture serveur

Le serveur dispose d'un système de sessions représentant chaque partie en cours et donc permet aussi a plusieurs clients de se connecter au serveur en même temps et chacun disposant d'une partie indépendante.

Le centre du serveur est la classe `Data` qui s'occupe de la gestion des sessions.
Ensuite les classes `Communication`, `GameOver`, `GameState` et `Start` contiennent les méthodes s'occupant de réceptionner les requêtes du client et les traiter.

Le fonctionnement du jeu est gérer principalement par 2 entités indépendante, latexParser et ruleParser.
LatexParser génère les expressions graphique (Latex + les règles applicable). RuleParser quand à lui s'occupe de lire le fichier de règle (config/rules.cfg). Actuellement toutes les sessions dispose des mêmes config, mais dans le futur on pourrais imaginé avoir des règle différente pour chaque partie.

Pour plus d'information sur le fonctionnement du backend se référer au wiki de [Kraken-Free-Dragon](https://github.com/pja35/Kraken-Free-Dragon/wiki).

![Architecture du Serveur](https://drive.google.com/uc?export=view&id=0BwI3BqLCkW55azhqVHBOYXZxM2c)
