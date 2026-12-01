# Wegenvignetregistratie

## Inleiding

Het traject Wegenvignetregistratie streeft naar het uitwisselen van wegenvignetregistraties via een REST API op het MAGDA platform.
Een wegenvignetregistratie is de inschrijving van een voertuig voor een wegenvignet, dat het recht geeft om gedurende een bepaalde periode gebruik te maken van het wegennet.
Het Implementatiemodel MAGDA-Wegenvignetregistratie is gebaseerd op het Implementatiemodel MAGDA-Voertuigregistratie en herbruikt verschillende elementen van Schema.org voor de gegevens over het voertuig.

## Verslagen en presentaties

De verslagen en presentaties van dit traject kan je terugvinden op het [Standaardenregister](https://data.vlaanderen.be/standaarden).

## In deze repository

Het EAP-bestand [OSLO-wegenvignetregistratie-IM.eap](./OSLO-wegenvignetregistratie-IM.eap) met de UML-diagrammen.\
Configuratie en bestanden voor het publiceren van de specs in de folders [config](./config), [site-skeleton](./site-skeleton) en [templates](./templates).\
Een [changelog](./resources/OSLO-wegenvignetregistratie-IM/artefacts/CHANGELOG.md) met wijzigingen tov vorige versies.\
Diverse resources:

- De [codelijsten](./resources/OSLO-wegenvignetregistratie-IM/artefacts/codelijsten) Brandstoftype, Euronorm, Motortype en MAGDA-Uitzonderingen.
- De [Swagger OpenAPI-beschrijving](./resources/OSLO-wegenvignetregistratie-IM/artefacts/swagger/MAGDA-REST-wegenvignetregistraties-Swagger.yaml) van de MAGDA REST-dienst wegenvignetregistraties. Deze verwijst naar de herbruikbare componenten (`components.yaml`), die bij publicatie door de OSLO-toolchain gegenereerd en ernaast gepubliceerd worden.
- Een map met [datavoorbeelden](./resources/OSLO-wegenvignetregistratie-IM/artefacts/datavoorbeelden), met een voorbeeldantwoord van de MAGDA REST-dienst.

## Issues

Via de tab [issues](https://github.com/Informatievlaanderen/OSLOthema-wegenvignetregistratie/issues) kan je opmerkingen en feedback over het model geven.

## Publicaties

<!--TODO: pas de DATUM aan als de standaard voorgelegd is op de WG en toon deze lijn pas als dat gebeurd is -->
<!--Volgende specificaties worden met de volgende status voorgelegd op WG datastandaarden van `DATUM`.-->

| Naam                   | Status        | Uitgiftedatum | VOC                                                                          | IMP                                                                                           |
| ---------------------- | ------------- | ------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Wegenvignetregistratie | Zonder status | 2026-10-09    | [Link](https://implementatie.data.vlaanderen.be/ns/magda/wegenvignetregistratie) | [Link](https://implementatie.data.vlaanderen.be/doc/implementatiemodel/magda/wegenvignetregistratie) |

<!-- ## Codelijsten



### Github actions - generate_codelist.yml

Deze workflow converteert een CSV-codelijst naar een Turtle (.ttl) RDF-bestand. Volg deze stappen om deze workflow te gebruiken:

1. Bereid uw CSV-bestand voor in het formaat dat wordt verwacht door de generator (bvb. `codelijsten/codelist.csv`)
2. Navigeer naar het tabblad **Actions** in de GitHub-repository
3. Selecteer de workflow **Convert the codelist.csv into a .ttl file**
4. Klik op **Run workflow** en geef het pad naar uw CSV-bestand op (bvb. `codelijsten/codelist.csv`)
5. De workflow voert het volgende uit:
   - Genereert een `.ttl`-bestand uit het opgegeven CSV-bestand
   - Verplaatst het gegenereerde bestand naar dezelfde map als uw CSV met de `.ttl`-extensie
   - Voert het gegenereerde bestand automatisch in en pusht het naar de repository

Het gegenereerde Turtle-bestand wordt opgeslagen naast uw CSV-bestand met dezelfde basisnaam maar met een `.ttl`-extensie. -->
