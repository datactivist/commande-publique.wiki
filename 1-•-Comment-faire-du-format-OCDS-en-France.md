> Que donneraient les données essentielles de la commande publique Françaises traduites au format international OCDS (Open Contracting Data Standard) ? 

## De quelles infos a-t-on besoin ?

Pour commencer à réaliser un fichier `.json` au standard `OCDS`, il faut les informations suivantes : 

* la version du standard OCDS utilisée : pour l'exemple qui suit, ça sera la version `1.1`
* l'URL de référence de la version : https://github.com/open-contracting/sample-data/tree/master/fictional-example/1.1 
* la date de publication/upload que vous voulez faire figurer  
* le nom de l'éditeur  
* le schéma d'identifiant de l'organisation, trouvable sur le site [org-id.guide](http://www.org-id.guide/)
  + exemple : en France, tout organisme enregistré au Registre du Commerce et des Sociétés aura pour schéma d'identification le RCS. Le schéma à utiliser est : `FR-RCS` ([http://org-id.guide/list/FR-RCS](http://org-id.guide/list/FR-RCS))
* l'ID de l'éditeur suivant ce schéma
  + pour la France, prendre le n° de SIREN de l'éditeur
* la licence sous laquelle sont publiées les données.
  
### À quelle phase de passation des marchés ces données font-elles référence ?

Dans le cas des **Données Essentielles**, il s'agit de la **phase d'attribution**. 
La phase d'attribution est définie par le standard OCDS par `Award`.

## Construction du fichier OCDS

### Header

| Header        |                                                              |
| ------------- | ------------------------------------------------------------ |
| uri           | "github" pour les sample data, mais mettre l'URL des données dès qu'elles sont sur un portail |
| version       | Always "1.1", until upgrade to a later version               |
| publisher     | Publisher name                                               |
| publishedDate | Date and time when the data was published                    |
| extensions    | None                                                         |

### Releases

| releases       |                                                         |
| -------------- | ------------------------------------------------------- |
| ocid           | Concatenation of OCID prefix and **`ndegdu_marche_ac`** |
| id             | `ndegdu_marche_ac`                                      |
| date           | `YYYY-MM-DD` + `Thh:mm:ssZ` **`date_de_notification`**  |
| tag            | **!! Super important** :  always "`award`"              |
| initiationType | Always "tender"                                         |

### Parties

| releases.parties      |                                                              |
| --------------------- | ------------------------------------------------------------ |
| name                  | Nom de l'acheteur                                            |
| id                    | **FR-RCS-`SIREN`**                                           |
| identifier.scheme     | **FR-RCS**                                                   |
| identifier.id         | SIREN                                                        |
| identifier.legalName  | **`nom_de_l_acheteur_ou_du_mandataire_en_cas_de_groupement`** |
| address.streetAddress | Adresse de l'acheteur (pas dans les DECP) Trouvable par exemple dans les  coordonnées de l’annuaire des profils d’acheteurs déposés par les éditeurs sur data.gouv.fr (colonne `coordonnnees`) |
| address.postalCode    | _Idem : voir les `coordonnées` de l’annuaire des profils d’acheteurs_ |
| address.locality      | _Idem : voir les `coordonnées` de l’annuaire des profils d’acheteurs_ |
| address.countryName   | Toujours : `France`                                          |
| contactPoint.url      | URL du site web de l'acheteur (pas le profil d'acheteur)     |
| roles                 | "buyer"                                                      |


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

### Awards

| releases.awards                  |                                                              |
| -------------------------------- | ------------------------------------------------------------ |
| id                               | **`ndegdu_marche_ac`**                                       |
| title                            | Pas de titre disponible dans les données essentielles        |
| description                      | **`intitule_objet_du_marche_et_du_lot`**                     |
| status                           | Le marché est attribué, le statut d'attribution selon OCDS sera dans le cas des Données Essentielles, toujours **`active`** |
| date                             | `YYYY-MM-DD` + `Thh:mm:ssZ`  **`date_de_notification`**          |
| value.amount                     | **`montant_total_du_marche_public_reconduction_comprise`**   |
| value.currency                   | EUR                                                          |
| suppliers.id                     | FR-RCS-`SIREN`                                          |
| suppliers.name                   | **`titulaire`**                                              |
| items.id                         | ??? Aucune idée                                              |
| items.description                | On remet **`intitule_objet_du_marche_et_du_lot`** ?          |
| items.classification.scheme      | Toujours le **`CPV`**                                        |
| items.classification.id          | **`code CPV`**                                               |
| items.classification.description | Description du lot si lot ?                                  |
| items.quantity                   | Applicable ?                                                 |
| items.unit.id                    | Applicable ?                                                 |
| items.unit.name                  | Applicable ?                                                 |
| items.unit.scheme                | **-**                                                        |
| items.unit.uri                   | **-**                                                        |
| items.value.amount               | **-**                                                        |
| items.value.currency             | **-**                                                        |
| contractPeriod.startDate         | **`date_de_signature`** au format `YYYY-MM-DDThh:mm:ssZ`       |
| contractPeriod.endDate           | **`date_de_signature`** + nombre de mois ?                   |
| Documents                        | Y a-t-il des **documents** produits notifiants l'attribution du marché ? |

### Ce qu'il reste à mapper

| Autres données existantes |                                                       |
| ------------------------- | ----------------------------------------------------- |
| mainProcurementCategory   | Travaux, fournitures, services, ...                   |
|                           | `lieu_principal_d_execution_des_services_ou_travaux`  |
|                           | `code_postal_du_lieu_principal_d_execution`           |
|                           | `procedure_aoo_pcn_mapa_mn`                           |
|                           | `nature`                                              |
|                           | `clause_d_insertion_sociale`                          |
|                           | `clause_environnementale`                             |
|                           | `date_de_l_aapc`                                      |
|                           | `date_de_signature`                                   |
|                           | `forme_du_prix_ferme_ferme_et_actualisable_revisable` |
|                           | `duree_en_mois_de_la_1ere_periode`                    |
|                           | `lot`  (`items`?)                                     |
|                           | `services`                                            |