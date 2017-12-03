#Cloner le dépôt :

`git clone -b master https://github.com/h0lyguy/MatureDragon.git`

# Installation du client

### Prérequis
[Node.js](https://nodejs.org/en/)

Installer electron :  
Se placer dans le répertoire du client ( LatexDragon-client )
Exécuter la commande :  
`npm install electron --save-dev`  
Cette commande installera electron LOCALEMENT en créant le fichier node_modules dans le répertoire courant.
Si vous obtenez une erreur lors de cette installation, vérifier que vous possédez bien la dernière version de Nodejs/npm.

# Installation du serveur
Se placer dans le répertoire du serveur : LatexDragon-server  
Compiler avec :
`gradle build`

Si vous avez une erreur de compilation :
`./gradlew`
