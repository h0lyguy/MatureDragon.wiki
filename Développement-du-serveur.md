Développement du serveur

# Précision sur le serveur

Le serveur utilise TomcatApache ainsi que l'api Jersey il est peut être intéressant d'aller faire un tour [ici](http://tomcat.apache.org/tomcat-7.0-doc/index.html) 

# S'y retrouver dans le code

Le client utilise une architecture sous forme "d'onglets" indépendant les uns des autres avec pour points commun l'objet Application.

Les fichier dans le dossier js/handlers sont les fichier qui contiennent toutes les fonctions utilisé par les onglets. Le dossier html contient tous les fichier html des différents onglets.

Tous les fichier javascript sont exporter sous forme de module, les fichiers qui commence par une majuscule sont des classes (elles aussi exporter sous forme de module). Vous pouvez accéder au contenu de n'importe quel module en faisant un const module = require('monmodule').

Pour plus d'informations sur ce que fait tel ou tel fichier la documentation du code source explique tout ce qu'il faut savoir.

# Modification d'une requête

# Ajouts d'une requête 

L'ajout d'une requête est plutôt simple. Pour cela il suffit de créer une classe dans le package apide la forme suivante : 

````
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;
import javax.ws.rs.core.MediaType;

@Path("/monurl")
public class requete {

    @GET
    @Path("/{id}")
    @Produces()
    public String answer( @PathParam("id") int id ) {
        return "Mon message lié a l'id";
    }    
}
````

On peut retrouver un tutoriel plus complet qui explique même comment faire pour implémenter son propre serveur [ici](http://www.supinfo.com/articles/single/1498-creer-une-api-java-avec-jersey-jackson)
