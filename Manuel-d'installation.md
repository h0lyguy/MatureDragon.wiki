# Installation du client

### Prérequis
[Node.js](https://nodejs.org/en/)

**PS:** Les versions d'electron et electron-packager présente dans le dépôt (dans le dossier nodes_modules) sont les versions linux.

## Linux

`git clone -b client https://github.com/Jean-Phillipe/LatexDragon`

## Windows et Mac

Pour Windows et Mac il va falloir re-télécharger electron vu que la version fournis avec le dépôt est la version linux.

Commencer par cloner le client normalement :

`git clone -b client https://github.com/Jean-Phillipe/LatexDragon`

Supprimer le dossier node_modules puis taper dans la console :

`npm install electron --save-dev`

# Installation du serveur

`git clone -b server https://github.com/Jean-Phillipe/LatexDragon`

Compiler avec :
`gradle build`

Si vous avez une erreur de compilation :
`./gradlew`
