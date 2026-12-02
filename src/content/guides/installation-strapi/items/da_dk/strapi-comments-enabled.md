Et boolsk felt på indholdstypen giver redaktører mulighed for at slå kommentarer fra for individuelle indlæg. Frontenden læser feltet og renderer kun widgetten, når kommentarer er aktiveret.

#### Tilføj feltet i Content-Type Builder

Content-Type Builder er kun tilgængelig, når Strapi kører i udviklingstilstand.

1. Åbn Content-Type Builder og vælg collection-typen, f.eks. Article.
2. Klik på Add another field og vælg Boolean.
3. Indtast `commentsEnabled` som navn. I de avancerede indstillinger skal du sætte standardværdien til `true`.
4. Klik på Finish, og klik derefter på Save.

Content-Type Builder skriver feltet til indholdstypens `schema.json`-fil, f.eks. `src/api/article/content-types/article/schema.json`. Attributten kan også tilføjes direkte i den fil:

[inline-code-attrs-start title = 'schema.json-attribut'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Tjek feltet i frontenden

REST API'en returnerer feltet sammen med de andre felter for indlægget. På Next.js-siden fra Trin 2 skal du kun rendere `FastComments`-komponenten, når feltet ikke er `false`:

[inline-code-attrs-start title = 'Betinget rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

Tjekket bruger `!== false`, så indlæg uden en værdi for feltet, f.eks. indlæg oprettet, før feltet blev tilføjet, stadig viser kommentarer.

At skjule widgetten sletter ikke indlæggets eksisterende kommentarer. De vises igen, når feltet sættes tilbage til `true`.