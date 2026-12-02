Hvert Contentful-entry har et unikt ID i sin `sys.id`-egenskab. Contentfuls `sys`-egenskaber kan ikke redigeres, så ID'et forbliver det samme, når en redaktør ændrer entryets slug, titel eller et hvilket som helst andet felt. Hvis man sender `sys.id` til FastComments som `urlId`, forbliver entryets kommentartråd knyttet til entryet, når dets slug eller sidens URL-struktur ændres.

Eksemplerne i denne guide bruger Contentfuls JavaScript-bibliotek, `contentful`, som kører i Node.js og i browseren:

[inline-code-attrs-start title = 'Installer Contentful-biblioteket'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Følgende modul opretter en Content Delivery API-klient og slår et blogindlæg op via dets slug. Det antager en indholdstype med ID'et `blogPost`, som har et `slug`-felt. Space-ID'et og Content Delivery API-adgangstoken læses fra miljøvariabler.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` returnerer en samling, hvis `items`-array indeholder de matchende entries. Hvert entry har et `sys`-objekt, som indeholder ID'et, og et `fields`-objekt med værdierne af indholdstypens felter. For entryet, der returneres ovenfor, er kommentartrådens ID `entry.sys.id`, for eksempel `5PeGS2SoZGSa4GuiQsigQu`.

Krav fra Content Delivery API, der gælder for denne forespørgsel:

- `content_type` er påkrævet, når forespørgslen filtrerer på `fields`.
- Lighedsfilteret `'fields.slug': slug` virker ikke på lange tekstfelter (API-type `Text`). Slug-feltet skal være et kort tekstfelt (API-type `Symbol`).