# Changelog

Alle noemenswaardige wijzigingen aan dit implementatiemodel worden in dit bestand bijgehouden.

Het formaat is gebaseerd op [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
en dit project volgt [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-01

### Added
- Codelijst MAGDA-Uitzonderingen (`codelijsten/MAGDA-Uitzonderingen.csv` en `.ttl`), conceptschema https://data.vlaanderen.be/id/conceptscheme/MAGDA/Mobiliteit/Uitzondering, met 13 uitzonderingscodes.
- Datavoorbeeld `datavoorbeelden/wegenvignetregistratie_envelope_1.jsonld`: een antwoord (WegenvignetRegistratieEnvelope) van de MAGDA REST-dienst dat geldig is volgens de OpenAPI-specificatie van versie 0.2.0.
- Elke enumeratie (Euronorm, Brandstoftype, Motortype) heeft nu ook in de JSON-LD-context en de SHACL de eigenschappen code (skos:notation) en voorkeursnaam (skos:prefLabel), waarmee een waarde uit een codelijst doorgegeven wordt. Voorheen stonden die alleen in de OpenAPI-specificatie, waardoor ze bij JSON-LD-verwerking verloren gingen.

### Changed
- De herbruikbare OpenAPI-componenten (`components.yaml`) worden niet langer manueel bijgehouden, maar door de OSLO-toolchain gegenereerd en naast de specificatie gepubliceerd. `MAGDA-REST-wegenvignetregistraties-Swagger.yaml` verwijst ernaar via `components.yaml#/components/schemas/...` in plaats van de schema's zelf te bevatten.
- In de OpenAPI-specificatie zijn de parameters Nummerplaat en Registratiedatum nu queryparameters (`in: query`). Voorheen waren ze als padparameters gedeclareerd zonder in het pad voor te komen, wat ongeldig is.
- Parameter Registratiedatum heeft `format: date`, in lijn met het attribuut Wegenvignetregistratie.registratieDatum (xsd:date).
- In de OpenAPI-specificatie is voorkeursnaam (Concept, Euronorm, Brandstoftype, Motortype) een object met `@value` en `@language` (`nl`), en Identificator.identificator een object met `@value` en optioneel `@type`. Voorheen waren beide een string.
- Problemdetail.status heeft type `integer` in plaats van `number`.
- `MAGDA-REST-wegenvignetregistraties-Swagger.yaml` bijgewerkt naar versie 0.2.0.
- Deze changelog is verplaatst naar `artefacts/CHANGELOG.md`, zodat hij mee gepubliceerd wordt en de link op de specificatiepagina werkt.
- `servers.url` verwijst naar de productieomgeving (https://implementatie.data.vlaanderen.be) in plaats van de testomgeving.
- Het patroon voor `@context` in WegenvignetRegistratieEnvelope is niet langer vast ingesteld op de testomgeving, maar verwijst naar de context van de omgeving waarin de specificatie gepubliceerd wordt.

### Removed
- Manueel bijgehouden `swagger/components.yaml` uit de repository (vervangen door de gegenereerde versie, zie hierboven).

## [0.1.0] - 2026-10-09

### Added
- Eerste publicatie van het implementatiemodel wegenvignetregistratie.
