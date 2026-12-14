Er zijn een paar endpoints om de aantallen op te halen, afhankelijk van wat je wilt en of je ze wilt ophalen vanuit een browser, server, of via de
API SDK.

## Openbare Commentaaraantallen

Je kunt de openbare commentaaraantallen ophalen via de widgets hierboven of via de API's die ze gebruiken. Deze API's zijn ongewijzigd sinds 2019 en
zullen nooit veranderen.

[inline-code-attrs-start title = 'Enkelvoudig Aantal Endpoint'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Dit retourneert een structuur zoals:

[inline-code-attrs-start title = 'Antwoord Enkelvoudig Aantal Endpoint'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

De eigenschap `postfix` is altijd inbegrepen.

[inline-code-attrs-start title = 'Bulk Aantal Endpoint'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Dit retourneert een structuur zoals:

[inline-code-attrs-start title = 'Antwoord Bulk Aantal Endpoint'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

Het object `counts` wordt alleen gevuld voor pagina's die aantallen hebben, dus behandel een `urlId` die ontbreekt in `counts` als nul reacties. Elke sleutel in `counts` is de `urlId` precies zoals je die hebt verzonden. De map `translations` is altijd aanwezig omdat deze wordt gebruikt voor de widget.

Je kunt tot 2.000 `urlIds` per aanvraag opvragen. Aanvragen met meer retourneren een `422` met de code `too-many-ids`. Om aantallen voor meer pagina's op te halen, splits ze dan over meerdere aanvragen.

Het bulk endpoint is de beste manier om aantallen te tonen voor een lijst met pagina's, zoals een artikelindex of een categoriepagina. Eén aanvraag dekt de hele lijst, vanuit de browser of vanaf je server. Er is geen API-sleutel nodig.

### Credits

Elke aanroep naar de openbare aantal-endpoints gebruikt één Small Widget Credit, en geen API-credits. Een bulk-aanroep gebruikt één credit, ongeacht hoeveel `urlIds` deze bevat, dus het ophalen van de aantallen voor een lijst van 50 artikelen in één bulk-aanroep kost 1 credit in plaats van 50.

### Gedrag Openbaar Endpoint / Caching

De openbare endpoints hebben een cachingmechanisme van 60 seconden om pieken in verkeer op te vangen. Intern is dit een per-thread LRU-cache in het geheugen op de server,
dus je kunt zien dat aantallen licht veranderen (tijdelijk omhoog en dan weer omlaag) wanneer mensen veel reacties achterlaten.

De openbare endpoints retourneren altijd het *totale* aantal reacties, niet het aantal hoofdreacties.

### Server-Side API's / SDK

De manier om reacties vanaf je server op te halen is door de [Pages API](/guide-api.html#page-structure) aan te roepen en het paginaobject op te halen, dat het totale aantal reacties
en het aantal hoofdreacties bevat. We bieden SDK's aan waarmee je deze API kunt aanroepen zonder handmatig het API-verzoek te construeren, en die getypeerde retourwaarden bieden.

`GET /api/v1/pages/by-url-id` retourneert een enkele pagina. `GET /api/v1/pages` retourneert elke pagina op je account in één antwoord, zonder paginering, dus op een site met
veel pagina's is het bedoeld voor een incidentele volledige synchronisatie, niet voor het weergeven van aantallen. Om aantallen voor veel pagina's tegelijk te tonen, gebruik je het bulk aantal endpoint hierboven.