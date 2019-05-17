The mapping process make a lot of questions and remarks to emerge. 
So we have compiled them below :

## Mapping report

#### Missing information to complete mapping
The FR-field `procedure_aoo_pcn_mapa_mn` for "procedure" should be mapped against the OCDS `procurementMethod` but the procedure mapping isn't validated yet. [Here's the open issue - #24](https://github.com/etalab/format-commande-publique/issues/24)

#### Informations existantes dans le dataset mais non utilisées par OCDS

* **la 2e partie du SIRET** (le NIC) 
Pour l'instant, uniquement le SIREN est utilisé pour identifier l'acheteur, car il correspond à l'URI sur opencorporates, et  le nom du service concerné est stocké dans le contactPoint, mais quel serait le champ adapté pour stocker le numéro d'établissement lui-même ?