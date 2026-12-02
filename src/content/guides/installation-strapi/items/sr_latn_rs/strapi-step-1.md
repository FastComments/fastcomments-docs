U Strapi 5, dokument grupiše verzije nacrta i objavljene verzije unosa za svaki lokal, a REST API identifikuje dokument preko njegovog `documentId`. Korišćenje `documentId` kao FastComments thread ID-a održava komentare vezane za unos kada se njegov slug, naslov ili URL promene.

Frontend obično učitava unos po njegovom slug-u. Primeri u ovom vodiču koriste collection type sa plural API ID-jem `articles` i poljem `slug`. Zamenite ih imenima vašeg sopstvenog content type-a i polja.

[inline-code-attrs-start title = 'Pronalaženje unosa po slug-u'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Odgovor sadrži odgovarajuće unose u nizu `data`. Svaki unos uključuje svoj `documentId`:

[inline-code-attrs-start title = 'Odgovor'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Koristite `data[0].documentId` kao thread ID. Ne koristite numerički `id`: u Strapi 5 se on razlikuje između lokalova istog dokumenta.

#### Pristup REST API-ju

Content type-ovi su privatni po podrazumevanju. Da biste omogućili frontendu da čita unose, uradite jedno od sledećeg:

- U admin panelu, otvorite Users & Permissions plugin > Roles, izmenite Public rolu, omogućite `find` akciju za content type i kliknite Save.
- Kreirajte Read-only token u Settings > Global settings > API Tokens i pošaljite ga u `Authorization: Bearer <token>` headeru. Token šaljite samo iz server-side koda kako ne bi bio izložen pregledačima.

#### Objavljeni sadržaj i lokalovi

REST API vraća objavljenu verziju dokumenata osim ako zahtev ne postavi `status=draft`. `documentId` je isti za nacrt i objavljenu verziju.

Svi lokalovi dokumenta dele jedan `documentId`, tako da svaki lokal unosa prikazuje isti thread komentara. Da biste zadržali odvojen thread po lokalu, kombinujte dve vrednosti, na primer `documentId + '-' + locale`.

#### Strapi 4

U Strapi 4, REST API odgovor ne uključuje `documentId`. Svaki unos ima numerički `id` i njegova polja su ugnježdena pod `attributes`. Koristite `data[0].id` kao thread ID i čitajte polja iz `data[0].attributes`.