# iWlz-levering: Leveringsregister 1

> [!IMPORTANT]
> **De documentatie is verhuisd.**
> De beschrijvingen van de notificaties, het raadplegen, de toegangscontrole en de autorisatiematrix staan niet meer in deze repository. Je vindt ze op de site **[Koppelvlakspecificaties iWlz Netwerkmodel](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/)**, onder [Leveringsregister](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/current/leveringsregister/).

[![Laatste release](https://img.shields.io/github/v/release/iStandaarden/iWlz-levering?include_prereleases&label=laatste%20release&style=flat-square)](https://github.com/iStandaarden/iWlz-levering/releases)

Deze repository bevat het GraphQL-schema en de query-templates van het Leveringsregister. De zorgaanbieder is bronhouder van dit register, dat onderdeel is van het iWlz Netwerkmodel.

**Status:** in ontwikkeling. Er is nog geen versie in productie en de specificaties kunnen nog wijzigen.

## Wat staat waar

| Onderdeel | Plek |
|:--|:--|
| GraphQL-schema | [gql-specificatie](gql-specificatie/) in deze repository |
| Query-templates per rol | [gql-query](gql-query/) in deze repository |
| Notificaties | [Koppelvlakspecificatie: notificaties](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/current/leveringsregister/leveringsregister-1/notificaties/) |
| Use-cases voor het raadplegen | [Koppelvlakspecificatie: raadplegen](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/current/leveringsregister/leveringsregister-1/raadplegen/) |
| Toegangscontrole per use-case | [Koppelvlakspecificatie: toegangscontrole](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/current/leveringsregister/leveringsregister-1/toegangscontrole/) |
| Autorisatiematrix | [Koppelvlakspecificatie: autorisatiematrix](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/current/leveringsregister/leveringsregister-1/autorisatiematrix/) |
| Gegevensmodel, regels en codelijsten | [Informatiemodel Leveringsregister 1](https://informatiemodel.istandaarden.nl/informatiemodel/iwlz/netwerk/leveringsregister-1/) |
| Algemene afspraken over het netwerk | [Afsprakenstelsel iWlz](https://istandaarden.github.io/Afsprakenstelsel-iWlz/current/) |

Nieuw met de koppelvlakspecificaties? Begin met de [leeswijzer](https://istandaarden.github.io/koppelvlakspecificatie-netwerkmodel/current/leeswijzer/).

## Scopes

Voor het raadplegen van het Leveringsregister vraag je een access-token aan met deze scope:

```text
registers/leveringsregister/leveringen/levering:read
```

De scopes voor [notificeren](https://istandaarden.github.io/Afsprakenstelsel-iWlz/current/applicatie/diensten/notificeren-en-melden/#34-scopes-voor-notificeren) en [melden](https://istandaarden.github.io/Afsprakenstelsel-iWlz/current/applicatie/diensten/notificeren-en-melden/#44-scopes-voor-melden) staan in het Afsprakenstelsel.

## Versies

Alle versies staan bij de [releases](https://github.com/iStandaarden/iWlz-levering/releases). De documentatie die vroeger in deze repository stond, is terug te vinden in de releases van vóór de verhuizing.

## Bijdragen
De repostitory wordt onderhouden door iStandaarden. Vragen, fouten en voorstellen kun je melden via de [issues](https://github.com/iStandaarden/iWlz_RequestForChange/issues/new/choose)
