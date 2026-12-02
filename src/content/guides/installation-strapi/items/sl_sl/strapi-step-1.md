V Strapi 5 dokument združuje osnutkovno in objavljeno različico vnosa za vsako lokalizacijo, REST API pa dokument identificira po njegovem `documentId`. Uporaba `documentId` kot ID-ja niti FastComments ohrani komentarje povezane z vnosom, tudi ko se njegov slug, naslov ali URL spremeni.

Frontend običajno naloži vnos po njegovem slugu. Primeri v tem priročniku uporabljajo vrsto zbirke z množilnim API ID `articles` in poljem `slug`. Zamenjajte jih z imeni lastne vrste vsebine in polja.

[inline-code-attrs-start title = 'Iskanje vnosa po slugu'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Odgovor vsebuje ujemajoče vnose v polju `data`. Vsak vnos vključuje svoj `documentId`:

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

Uporabite `data[0].documentId` kot ID niti. Ne uporabite številskega `id`: v Strapi 5 se ta razlikuje med lokalizacijami istega dokumenta.

#### Dostop do REST API

Vrste vsebine so privzeto zasebne. Da frontend lahko bere vnose, naredite eno od naslednjega:

- V admin panelu odprite Users & Permissions plugin > Roles, uredite vlogo Public, omogočite akcijo `find` za vrsto vsebine in kliknite Save.
- Ustvarite token Read-only v Settings > Global settings > API Tokens in ga pošljite v glavi `Authorization: Bearer <token>`. Token pošiljajte samo iz strežniške kode, da ne bo izpostavljen brskalnikom.

#### Objavljena vsebina in lokalizacije

REST API vrne objavljeno različico dokumentov, razen če zahteva nastavi `status=draft`. `documentId` je enak za osnutkovno in objavljeno različico.

Vse lokalizacije dokumenta si delijo en `documentId`, zato vsaka lokalizacija vnosa prikaže isto nit komentarjev. Za ločeno nit na lokalizacijo združite obe vrednosti, na primer `documentId + '-' + locale`.

#### Strapi 4

V Strapi 4 odgovor REST API ne vključuje `documentId`. Vsak vnos ima številski `id`, njegova polja pa so gnezdena pod `attributes`. Uporabite `data[0].id` kot ID niti in berite polja iz `data[0].attributes`.