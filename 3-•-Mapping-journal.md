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