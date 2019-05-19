> Que donneraient les données essentielles de la commande publique Françaises traduites au format international OCDS (Open Contracting Data Standard) ? 

## De quelles infos a-t-on besoin ?

Pour commencer à réaliser un fichier `.json` au standard `OCDS`, il faut les informations suivantes : 

* version du standard OCDS utilisée : pour l'exemple qui suit, ça sera la version `1.1`
* l'url de référence de la version : https://github.com/open-contracting/sample-data/tree/master/fictional-example/1.1 
* la date de publication/upload que vous voulez faire figurer  
* le nom de l'éditeur  
* Le schéma d'identifiant de l'organisation, trouvable sur le site [org-id.guide](http://www.org-id.guide/)

Exemple : en France, tout organisme enregistrée au registre du commerce aura pour schéma d'identification le RCS. Le schéma a utiliser est : `FR-RCS` ([http://org-id.guide/list/FR-RCS](http://org-id.guide/list/FR-RCS))
* l'ID de l'éditeur suivant ce schéma.   

Pour la France, prendre le n° de SIREN de l'éditeur
* Licence sous laquelle sont publiées les données
  
### À quelle phase de passation des marchés ces données font-elles référence ?

Dans le cas des **Données Essentielles**, il s'agit de la **phase d'attribution**. 
La phase d'attribution est définie par le standard OCDS par `Award`. 



