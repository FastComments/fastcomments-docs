U Strapi 5 dokument grupira verzije nacrta i objavljene verzije unosa za svaki lokal, a REST API identificira dokument prema njegovom `documentId`. Korištenje `documentId` kao FastComments ID-a niti zadržava komentare vezane uz unos kada se njegov slug, naslov ili URL promijeni.

Frontend obično učitava unos prema njegovom slugu. Primjeri u ovom vodiču koriste tip kolekcije s pluralnim API ID-om `articles` i poljem `slug`. Zamijenite ih nazivima vlastitog tipa sadržaja i polja.

[inline-code-attrs-start title = 'Pronalaženje unosa prema slugu'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Koristite `data[0].documentId` kao ID niti. Ne koristite numerički `id`: u Strapi 5 on se razlikuje između lokalâ istog dokumenta.

#### Pristup REST API-ju

Tipovi sadržaja su prema zadanim postavkama privatni. Da biste omogućili frontendu čitanje unosa, učinite jedno od sljedećeg:

- U admin panelu otvorite Users & Permissions plugin > Roles, uredite ulogu Public, omogućite akciju `find` za tip sadržaja i kliknite Save.
- Kreirajte token samo za čitanje (Read-only) u Settings > Global settings > API Tokens i pošaljite ga u zaglavlju `Authorization: Bearer <token>`. Token šaljite samo iz koda na strani servera kako ne bi bio izložen preglednicima.

#### Objavljeni sadržaj i lokali

REST API vraća objavljenu verziju dokumenata osim ako zahtjev ne postavi `status=draft`. `documentId` je isti za verziju nacrta i objavljenu verziju.

Svi lokali dokumenta dijele jedan `documentId`, pa svaki lokal unosa prikazuje istu nit komentara. Da biste zadržali zasebnu nit po lokalu, kombinirajte dvije vrijednosti, na primjer `documentId + '-' + locale`.

#### Strapi 4

U Strapi 4 odgovor REST API-ja ne uključuje `documentId`. Svaki unos ima numerički `id`, a njegova polja su ugniježđena pod `attributes`. Koristite `data[0].id` kao ID niti i čitajte polja iz `data[0].attributes`.