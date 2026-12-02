Elke Contentful-entry heeft een unieke ID in zijn `sys.id`-property. Contentful's `sys`-properties kunnen niet worden bewerkt, dus de ID blijft hetzelfde wanneer een redacteur de slug, titel of een ander veld van de entry wijzigt. Het doorgeven van `sys.id` aan FastComments als `urlId` zorgt ervoor dat de commentaarthread van de entry aan de entry gekoppeld blijft wanneer de slug of de URL-structuur van de site verandert.

De voorbeelden in deze handleiding gebruiken Contentful's JavaScript-bibliotheek, `contentful`, die draait in Node.js en in de browser:

[inline-code-attrs-start title = 'Installeer de Contentful-bibliotheek'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

De volgende module maakt een Content Delivery API-client aan en zoekt een blogpost-entry op basis van de slug. Er wordt aangenomen dat er een content type bestaat met de ID `blogPost` dat een `slug`-veld heeft. De space ID en het Content Delivery API-toegangstoken worden gelezen uit omgevingsvariabelen.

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

`getEntries` geeft een collectie terug waarvan de `items`-array de overeenkomende entries bevat. Elke entry heeft een `sys`-object, dat de ID bevat, en een `fields`-object met de waarden van de velden van het content type. Voor de hierboven geretourneerde entry is de commentaarthread-ID `entry.sys.id`, bijvoorbeeld `5PeGS2SoZGSa4GuiQsigQu`.

Vereisten van de Content Delivery API die van toepassing zijn op deze query:

- `content_type` is verplicht wanneer de query filtert op `fields`.
- Het gelijkheidsfilter `'fields.slug': slug` werkt niet op long text-velden (API-type `Text`). Het slug-veld moet een short text-veld zijn (API-type `Symbol`).