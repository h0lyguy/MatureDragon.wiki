# Développement du client

### Précision sur le client
Le client utilise énormément jQuery et les modules CommonJS (système de module de Node.js) donc des connaissances sur ces 2 API sont nécessaire si vous souhaitez continuer le développement de client.

Le client est simplement une interface graphique qui utilise l'API LatexDragon, rien ne vous empêche de créer votre propre client.

### S'y retrouver dans le code
Le client utilise une architecture sous forme "d'onglets"  indépendant les uns des autres avec pour points commun l'objet `Application`.

Les fichier dans le dossier js/handlers sont les fichier qui contiennent toutes les fonctions utiliser par les onglets. Le dossier html contient tous les fichier html des différents onglets.

Tous les fichier javascript sont exporter sous forme de module, les fichiers qui commence par une majuscule sont des classes (elles aussi exporter sous forme de module). Vous pouvez accéder au contenu de n'importe quel module en faisant un `const module = require('monmodule')`.

Pour plus d'informations sur ce que fait tel ou tel fichier la documentation du code source explique tout ce qu'il faut savoir.


### Modification des fonctionnalités
Le plus souvent une fonctionnalité du client est lier à un bouton ou un évènement (click, ipc..), si vous souhaitez modifié une fonctionnalité déjà existante il vous faut trouver la fonction qui est responsable de la fonctionnalité, pour ça si c'est un bouton vous pouvez regarder dans les fichier html quel fonction appelle le bouton ou si c'est un event handler vous devrez pouvoir trouver la fonction dans le fichier du module handler de l'onglet courant.

### Ajouts de fonctionnalités 
Ajouter une fonctionnalité à un onglet existant est assez simple, vous pouvez rajouter votre fonction dans le module correspondant à l'onglet et ensuite par exemple rajouter un bouton dans le fichier html qui appelle votre fonction ou utiliser la méthode init des modules handler pour ajouter votre fonction à un évènement.

### Création "d'onglets"
Si vous souhaiter créer votre propre