# Voertuigkenmerken

## Inleiding

Het traject Voertuigkenmerken streeft naar het uitwisselen van de kenmerken van geregistreerde voertuigen via een REST API op het MAGDA platform.
De dienst geeft voor een nummerplaat en een tijdstip de registratie van het voertuig terug, met de kenmerken van het voertuig en de motor zoals ze op dat tijdstip gelden.
Het Implementatiemodel MAGDA-Voertuigkenmerken is gebaseerd op het vocabularium OSLO Voertuigregistratie en herbruikt verschillende elementen van Schema.org voor de gegevens over het voertuig.

Het traject is gestart als Wegenvignetregistratie. Het Implementatiemodel MAGDA-Wegenvignetregistratie (v0.1.0 en v0.2.0) blijft beschikbaar via de tags [v0.1.0](https://github.com/Informatievlaanderen/OSLOthema-wegenvignetregistratie/tree/v0.1.0) en [v0.2.0](https://github.com/Informatievlaanderen/OSLOthema-wegenvignetregistratie/tree/v0.2.0) van deze repository.
Het Implementatiemodel MAGDA-Voertuigkenmerken volgt het op, vanaf versie 0.2.0 (tag `voertuigkenmerken-v0.2.0`).

## Verslagen en presentaties

De verslagen en presentaties van dit traject kan je terugvinden op het [Standaardenregister](https://data.vlaanderen.be/standaarden).

## In deze repository

Het EAP-bestand [OSLO-voertuigkenmerken-IM.eap](./OSLO-voertuigkenmerken-IM.eap) met de UML-diagrammen.\
Configuratie en bestanden voor het publiceren van de specs in de folders [config](./config), [site-skeleton](./site-skeleton) en [templates](./templates).\
Een [changelog](./resources/OSLO-voertuigkenmerken-IM/artefacts/CHANGELOG.md) met wijzigingen tov vorige versies.\
Diverse resources:

- De [codelijsten](./resources/OSLO-voertuigkenmerken-IM/artefacts/codelijsten) Brandstoftype, Euronorm, Motortype en MAGDA-Uitzonderingen.
- De [Swagger OpenAPI-beschrijving](./resources/OSLO-voertuigkenmerken-IM/artefacts/swagger/MAGDA-REST-voertuigkenmerken-Swagger.yaml) van de MAGDA REST-dienst voertuigkenmerken. Deze verwijst naar de herbruikbare componenten (`components.yaml`), die bij publicatie door de OSLO-toolchain gegenereerd en ernaast gepubliceerd worden.
- Een map met [datavoorbeelden](./resources/OSLO-voertuigkenmerken-IM/artefacts/datavoorbeelden), met een voorbeeldantwoord van de MAGDA REST-dienst.

## Issues

Via de tab [issues](https://github.com/Informatievlaanderen/OSLOthema-wegenvignetregistratie/issues) kan je opmerkingen en feedback over het model geven.

## Publicaties

| Naam                   | Versie | Status        | Uitgiftedatum | VOC                                                                              | IMP                                                                                               |
| ---------------------- | ------ | ------------- | ------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Voertuigkenmerken      | 0.2.0  | Zonder status | 2026-12-10    | [Link](https://implementatie.data.vlaanderen.be/ns/magda/voertuigkenmerken)      | [Link](https://implementatie.data.vlaanderen.be/doc/implementatiemodel/magda/voertuigkenmerken)      |
| Wegenvignetregistratie | 0.2.0  | Zonder status | 2026-12-01    | [Link](https://implementatie.data.vlaanderen.be/ns/magda/wegenvignetregistratie) | [Link](https://implementatie.data.vlaanderen.be/doc/implementatiemodel/magda/wegenvignetregistratie) |
