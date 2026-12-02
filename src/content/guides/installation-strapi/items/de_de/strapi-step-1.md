In Strapi 5 gruppiert ein Dokument die Entwurfs- und die veröffentlichte Version eines Eintrags für jede Sprache, und die REST-API identifiziert ein Dokument über seine `documentId`. Die Verwendung der `documentId` als FastComments-Thread-ID sorgt dafür, dass Kommentare am Eintrag bleiben, wenn sich sein Slug, Titel oder seine URL ändert.

Das Frontend lädt einen Eintrag normalerweise über seinen Slug. Die Beispiele in dieser Anleitung verwenden einen Collection Type mit der pluralen API-ID `articles` und einem `slug`-Feld. Ersetzen Sie diese durch die Namen Ihres eigenen Content-Typs und Feldes.

[inline-code-attrs-start title = 'Eintrag per Slug finden'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Die Antwort enthält die passenden Einträge im `data`-Array. Jeder Eintrag enthält seine `documentId`:

[inline-code-attrs-start title = 'Antwort'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Verwenden Sie `data[0].documentId` als Thread-ID. Verwenden Sie nicht die numerische `id`: In Strapi 5 unterscheidet sie sich zwischen den Sprachversionen desselben Dokuments.

#### Zugriff auf die REST-API

Content-Typen sind standardmäßig privat. Damit das Frontend Einträge lesen kann, führen Sie eine der folgenden Aktionen aus:

- Öffnen Sie im Admin-Panel Users & Permissions plugin > Roles, bearbeiten Sie die Rolle Public, aktivieren Sie die Aktion `find` für den Content-Typ und klicken Sie auf Save.
- Erstellen Sie ein Read-only-Token unter Settings > Global settings > API Tokens und senden Sie es im Header `Authorization: Bearer <token>`. Senden Sie das Token nur aus serverseitigem Code, damit es nicht im Browser sichtbar wird.

#### Veröffentlichte Inhalte und Sprachversionen

Die REST-API gibt die veröffentlichte Version von Dokumenten zurück, sofern die Anfrage nicht `status=draft` setzt. Die `documentId` ist für die Entwurfs- und die veröffentlichte Version identisch.

Alle Sprachversionen eines Dokuments teilen sich eine `documentId`, daher zeigt jede Sprachversion eines Eintrags denselben Kommentar-Thread an. Um einen separaten Thread pro Sprachversion zu erhalten, kombinieren Sie beide Werte, z. B. `documentId + '-' + locale`.

#### Strapi 4

In Strapi 4 enthält die REST-API-Antwort keine `documentId`. Jeder Eintrag hat eine numerische `id` und seine Felder sind unter `attributes` verschachtelt. Verwenden Sie `data[0].id` als Thread-ID und lesen Sie die Felder aus `data[0].attributes`.