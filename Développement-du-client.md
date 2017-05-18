# Développement du client

### Précision sur le client
Le client utilise énormément jQuery et les modules CommonJS (système de module de Node.js) donc des connaissances sur ces 2 API sont nécessaire si vous souhaitez continuer le développement de client.

Le client est simplement une interface graphique qui utilise l'API LatexDragon, rien ne vous empêche de créer votre propre client.

### Se retrouver dans le code
Le client utilise une architecture sous forme "d'onglets"  indépendant les uns des autres avec pour points commun l'objet `Application`.

Les fichier dans le dossier js/handlers sont les fichier qui contiennent toutes les fonctions utiliser par les onglets. Le dossier html contient tous les fichier html des différents onglets.

Tous les fichier javascript sont exporter sous forme de module, les fichiers qui commence par une majuscule sont des classes (elles aussi exporter sous forme de module). Vous pouvez accéder au contenu de n'importe quel module en faisant un `const module = require('monmodule')`


### Modification des fonctionnalités
Si vous souhaitez modifié une fonctionnalité déjà existante vous pouvez chercher dans le code où ce trouve cette fonctionnalité en

### Ajouts de fonctionnalités 
Si vous souhaitez ajouter une fonctionnalité à l'éxistant

### Création "d'onglets"
Si vous souhaiter créer votre propre