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

| Header        |                                                              |
| ------------- | ------------------------------------------------------------ |
| uri           | "github" pour les sample data, mais à mettre l'url des données dès qu'elles sont sur un portail |
| version       | Always "1.1", until upgrade to a later version               |
| publisher     | Publisher name                                               |
| publishedDate | Date and time when the data was published                    |
| extensions    | None                                                         |

| releases       |                                                         |
| -------------- | ------------------------------------------------------- |
| ocid           | Concatenation of OCID prefix and **`ndegdu_marche_ac`** |
| id             | `ndegdu_marche_ac`                                      |
| date           | YYYY-MM-DD + Thh:mm:ssZ  **`date_de_notification`**     |
| tag            | **!! Super important** :  always "`award`"              |
| initiationType | Always "tender"                                         |

| releases.parties      |                                                              |
| --------------------- | ------------------------------------------------------------ |
| name                  | Nom de l'acheteur                                            |
| id                    | **FR-RCS + SIREN**                                           |
| identifier.scheme     | **FR-RCS**                                                   |
| identifier.id         | SIREN                                                        |
| identifier.legalName  | **`nom_de_l_acheteur_ou_du_mandataire_en_cas_de_groupement`** |
| address.streetAddress | Adresse de l'acheteur (pas dans les DECP) Trouvable par exemple dans les  coordonnées de l’annuaire des profils d’acheteurs déposés par les éditeurs sur Data.gouv (colonne `coordonnnees`) |
| address.postalCode    | _Idem : voir les `coordonnées` de l’annuaire des profils d’acheteurs_ |
| address.locality      | _Idem : voir les `coordonnées` de l’annuaire des profils d’acheteurs_ |
| address.countryName   | Toujours : `France`                                          |
| contactPoint.url      | URL du site web de l'acheteur (pas le profil d'acheteur)     |
| roles                 | buyer                                                        |


> Pourquoi ne pas utiliser l'[API Sirene](https://api.insee.fr/catalogue/site/themes/wso2/subthemes/insee/pages/item-info.jag?name=Sirene&version=V3&provider=insee#!/Etablissement/findSiretByQ) pour insérer des informations sur l'identité et les coordonnées des acheteurs et des parties ? 
Champs disponibles : 

* "`denominationUniteLegale`": "string",
* "`activitePrincipaleUniteLegale`": "string",
* "`adresseEtablissement`"
* "`complementAdresseEtablissement`": "string",
  * "`numeroVoieEtablissement`": "string",
  * "`typeVoieEtablissement`": "string",
  * "`libelleVoieEtablissement`": "string",
  * "`codePostalEtablissement`": "string",
  * "`libelleCommuneEtablissement`": "string",
  * "`libelleCommuneEtrangerEtablissement`": "string",
  * "`codePaysEtrangerEtablissement`": "string",
  * "`libellePaysEtrangerEtablissement`": "string"
