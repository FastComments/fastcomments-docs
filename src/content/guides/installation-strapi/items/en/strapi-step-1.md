In Strapi 5, a document groups the draft and published versions of an entry for every locale, and the REST API identifies a document by its `documentId`. Using the `documentId` as the FastComments thread ID keeps comments attached to the entry when its slug, title, or URL changes.

The frontend usually loads an entry by its slug. The examples in this guide use a collection type with the plural API ID `articles` and a `slug` field. Replace them with the names of your own content type and field.

[inline-code-attrs-start title = 'Find an Entry by Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

The response contains the matching entries in the `data` array. Each entry includes its `documentId`:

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

Use `data[0].documentId` as the thread ID. Do not use the numeric `id`: in Strapi 5 it differs between locales of the same document.

#### Access to the REST API

Content types are private by default. To allow the frontend to read entries, do one of the following:

- In the admin panel, open Users & Permissions plugin > Roles, edit the Public role, enable the `find` action for the content type, and click Save.
- Create a Read-only token in Settings > Global settings > API Tokens and send it in the `Authorization: Bearer <token>` header. Send the token only from server-side code so that it is not exposed to browsers.

#### Published content and locales

The REST API returns the published version of documents unless the request sets `status=draft`. The `documentId` is the same for the draft and the published version.

All locales of a document share one `documentId`, so every locale of an entry shows the same comment thread. To keep a separate thread per locale, combine the two values, for example `documentId + '-' + locale`.

#### Strapi 4

In Strapi 4, the REST API response does not include `documentId`. Each entry has a numeric `id` and its fields are nested under `attributes`. Use `data[0].id` as the thread ID and read fields from `data[0].attributes`.
