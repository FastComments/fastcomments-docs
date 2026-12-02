In Strapi 5 groepeert een document de concept- en gepubliceerde versies van een entry voor elke locale, en identificeert de REST API een document via zijn `documentId`. Door de `documentId` als FastComments thread ID te gebruiken blijven comments gekoppeld aan de entry wanneer de slug, titel of URL verandert.

De frontend laadt een entry meestal via de slug. De voorbeelden in deze handleiding gebruiken een collection type met het meervoudige API ID `articles` en een `slug` veld. Vervang deze door de namen van je eigen content type en veld.

[inline-code-attrs-start title = 'Een entry zoeken op slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

De response bevat de overeenkomende entries in de `data` array. Elke entry bevat zijn `documentId`:

[inline-code-attrs-start title = 'Response'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Gebruik `data[0].documentId` als thread ID. Gebruik niet de numerieke `id`: in Strapi 5 verschilt deze tussen locales van hetzelfde document.

#### Toegang tot de REST API

Content types zijn standaard privé. Om de frontend toe te staan entries te lezen, doe je een van de volgende dingen:

- Open in het admin paneel de Users & Permissions plugin > Roles, bewerk de rol Public, schakel de `find` actie in voor het content type en klik op Save.
- Maak een Read-only token aan in Settings > Global settings > API Tokens en stuur het in de `Authorization: Bearer <token>` header. Stuur het token alleen vanuit server-side code zodat het niet zichtbaar is voor browsers.

#### Gepubliceerde content en locales

De REST API retourneert de gepubliceerde versie van documenten, tenzij het request `status=draft` instelt. De `documentId` is hetzelfde voor de concept- en de gepubliceerde versie.

Alle locales van een document delen één `documentId`, dus elke locale van een entry toont dezelfde comment thread. Om een aparte thread per locale te behouden, combineer je de twee waarden, bijvoorbeeld `documentId + '-' + locale`.

#### Strapi 4

In Strapi 4 bevat de REST API response geen `documentId`. Elke entry heeft een numerieke `id` en de velden zijn genest onder `attributes`. Gebruik `data[0].id` als thread ID en lees de velden uit `data[0].attributes`.