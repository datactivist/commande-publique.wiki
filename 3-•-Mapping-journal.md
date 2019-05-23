The mapping process make a lot of questions and remarks to emerge. 
So we have compiled them below :

## Mapping report

* Better to use the "**FR-RCS**" ([Trade and Companies Register](http://org-id.guide/list/FR-RCS)) schema rather than "**FR-INSEE**" who is depreciated, see [http://org-id.guide](http://org-id.guide/list/FR-INSEE).

#### Missing information to complete mapping
* **Procedure** 
The FR-field `procedure_aoo_pcn_mapa_mn` for "procedure" should be mapped against the OCDS `procurementMethod` but the procedure mapping isn't validated yet. [Here's the open issue - #24](https://github.com/etalab/format-commande-publique/issues/24)

#### Information present in the dataset but unmappable in OCDS

* **2nd part of SIRET code (NIC)**
In DECP, the buyer is identified by its SIRET code, composed of the SIREN code identifying the legal unit (business or association) plus an internal ranking number (NIC) to uniquely identify establishments and facilities.
In OCDS, it is common to retrieve the URI of a party through the opencorporates database that only uses the SIREN code.
Our current choice is to use the SIREN code for consistency but this leaves no proper place in the OCDS format to store the SIRET code. The name of the establishment can be stored in `contactPoint`, but what would be the appropriate field to store the establishment number itself?

## Notes on mapping:

* **SIREN / SIRET codes** :
Discuss using `parties.additionalIdentifiers` to disclose full SIRET code.

> Type: `array[Identifier]`	 	 
> Description: A list of additional / supplemental identifiers for the organization or participant, using the organization identifier guidance. This could be used to provide an internally used identifier for this organization in addition to the primary legal entity identifier.


* **À propos de :** `Nom_de_l_acheteur_ou_du_mandataire_en_cas_de_groupement`:

Discuss what this field is used for (c.f. [legislation](https://framacalc.org/france-vs-ocds))
--> _This is used to display the legal name_

* **À propos de :** `Procedure_aoo_pcn_mapa_mn`

Discuss publishing in `tender.procurementMethodDetails` (and mapping to `.procurementMethod`).
--> _Absolutely. The mapping to `.procurementMethod` has been submitted to validation by the Legal procurement office. See [this issue #24](https://github.com/etalab/format-commande-publique/issues/24)_

* **Nature**    

May be a local extension for now, need to understand how important it is to have these values in the same field as they seem to describe different things. See [#784](https://github.com/open-contracting/standard/issues/784 ) and [#750](https://github.com/open-contracting/standard/issues/750).


* **À propos de :** `Annee_de_notification`    

Does this always match the year portion of `date_de_notification` ? If so recommend omitting this, otherwise local extension (see [#723](https://github.com/open-contracting/standard/issues/723)).
--> _Ok. Makes sense._

* **À propos de :** `Lieu_principal_d_execution_des_services_ou_travaux`

Declare location extension
Can `.countryName` always be populated with France? --> _sure._
