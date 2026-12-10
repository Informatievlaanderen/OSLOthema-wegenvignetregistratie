# Changelog

Alle noemenswaardige wijzigingen aan dit implementatiemodel worden in dit bestand bijgehouden.

Het formaat is gebaseerd op [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
en dit project volgt [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-10

Eerste publicatie van het implementatiemodel voertuigkenmerken. Het volgt het [implementatiemodel wegenvignetregistratie](https://implementatie.data.vlaanderen.be/doc/implementatiemodel/magda/wegenvignetregistratie/v0.2.0) v0.2.0 op: de MAGDA REST-dienst geeft generiek de kenmerken van een geregistreerd voertuig terug, niet langer een wegenvignetregistratie.

Het versienummer sluit aan bij wegenvignetregistratie v0.2.0. Een versie 0.1.0 van het implementatiemodel voertuigkenmerken is nooit gepubliceerd; de eerdere wijzigingen staan in de [changelog van wegenvignetregistratie](https://github.com/Informatievlaanderen/OSLOthema-wegenvignetregistratie/blob/v0.2.0/resources/OSLO-wegenvignetregistratie-IM/artefacts/CHANGELOG.md). Hieronder staan de wijzigingen ten opzichte van wegenvignetregistratie v0.2.0.

### Added
- Attribuut Registratie.datum (DateTime [1..1], `dct:date`): het tijdstip waarvoor de gegevens van de registratie opgevraagd werden. Het is gelijk aan de queryparameter `registratiedatum`.
- Attribuut Problemdetail.errors (Error [0..*]) en klasse Error, overgenomen uit het [implementatiemodel Generiek](https://implementatie.data.vlaanderen.be/doc/implementatiemodel/generiek): de afzonderlijke fouten achter een probleem, bijvoorbeeld elke validatiefout bij een 400.

### Changed
- De envelop heet VoertuigKenmerkenEnvelope (was WegenvignetRegistratieEnvelope), met URI https://implementatie.data.vlaanderen.be/ns/magda/voertuigkenmerken#VoertuigKenmerkenEnvelope.
- VoertuigKenmerkenEnvelope.data bevat rechtstreeks Registratie-items. Als er geen registraties gevonden zijn, ontbreekt `data` en legt een Uitzondering in `warning` uit wat niet gevonden werd.
- Registratie.nummerplaat en Nummerplaat.registratienummer zijn verplicht ([0..1] -> [1..1]).
- De OpenAPI-specificatie `MAGDA-REST-voertuigkenmerken-Swagger.yaml` beschrijft de MAGDA REST-dienst voertuigkenmerken: pad `/voertuigkenmerken`, queryparameters `nummerplaat` en `registratiedatum` (date-time), OAuth2 via ACM, X-Correlation-Id in elke response, en de antwoorden 400, 401, 403, 412, 429, 500, 502, 503 en 504. Een niet-gevonden registratie geeft geen 404 meer, maar een 200 met een Uitzondering in `warning`.

### Removed
- Klasse Wegenvignetregistratie en haar attributen registratieDatum en heeftVoertuigregistratie.
