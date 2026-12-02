I Strapi 5 grupperer et dokument kladde- og publiceret versionen af en post for hver lokalitet, og REST API'en identificerer et dokument via dets `documentId`. Ved at bruge `documentId` som FastComments-tråd-ID forbliver kommentarer knyttet til posten, når dens slug, titel eller URL ændres.

Frontenden indlæser normalt en post via dens slug. Eksemplerne i denne guide bruger en collection type med det flertals-API-ID `articles` og et `slug`-felt. Erstat dem med navnene på din egen indholdstype og dit felt.

[inline-code-attrs-start title = 'Find en post via slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Svaret indeholder de matchende poster i `data`-arrayet. Hver post inkluderer sit `documentId`:

[inline-code-attrs-start title = 'Svar'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Brug `data[0].documentId` som tråd-ID. Brug ikke den numeriske `id`: i Strapi 5 adskiller den sig mellem lokaliteterne for det samme dokument.

#### Adgang til REST API'en

Indholdstyper er private som standard. For at give frontenden mulighed for at læse poster skal du gøre et af følgende:

- I admin-panelet skal du åbne Users & Permissions plugin > Roles, redigere rollen Public, aktivere handlingen `find` for indholdstypen og klikke på Save.
- Opret en Read-only-token i Settings > Global settings > API Tokens, og send den i headeren `Authorization: Bearer <token>`. Send kun tokenen fra server-side-kode, så den ikke eksponeres for browsere.

#### Publiceret indhold og lokaliteter

REST API'en returnerer den publicerede version af dokumenter, medmindre anmodningen angiver `status=draft`. `documentId` er det samme for kladde- og den publicerede version.

Alle lokaliteter for et dokument deler ét `documentId`, så hver lokalitet for en post viser den samme kommentartråd. For at holde en separat tråd pr. lokalitet kan du kombinere de to værdier, f.eks. `documentId + '-' + locale`.

#### Strapi 4

I Strapi 4 inkluderer REST API-svaret ikke `documentId`. Hver post har en numerisk `id`, og dens felter er indlejret under `attributes`. Brug `data[0].id` som tråd-ID, og læs felter fra `data[0].attributes`.