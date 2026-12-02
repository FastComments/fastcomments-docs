Jeder Contentful-Eintrag hat eine eindeutige ID in seiner `sys.id`-Eigenschaft. Die `sys`-Eigenschaften von Contentful können nicht bearbeitet werden, daher bleibt die ID gleich, wenn ein Redakteur den Slug, den Titel oder ein anderes Feld des Eintrags ändert. Wenn `sys.id` als `urlId` an FastComments übergeben wird, bleibt der Kommentar-Thread des Eintrags mit dem Eintrag verknüpft, selbst wenn sich der Slug oder die URL-Struktur der Website ändert.

Die Beispiele in dieser Anleitung verwenden die JavaScript-Bibliothek von Contentful, `contentful`, die in Node.js und im Browser läuft:

[inline-code-attrs-start title = 'Installieren der Contentful-Bibliothek'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Das folgende Modul erstellt einen Content Delivery API-Client und sucht einen Blogbeitrag anhand seines Slugs. Es nimmt einen Inhaltstyp mit der ID `blogPost` an, der ein `slug`-Feld besitzt. Die Space-ID und das Content Delivery API-Access-Token werden aus Umgebungsvariablen gelesen.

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

`getEntries` gibt eine Sammlung zurück, deren `items`-Array die passenden Einträge enthält. Jeder Eintrag hat ein `sys`-Objekt, das die ID enthält, sowie ein `fields`-Objekt mit den Werten der Felder des Inhaltstyps. Für den oben zurückgegebenen Eintrag lautet die Kommentar-Thread-ID `entry.sys.id`, zum Beispiel `5PeGS2SoZGSa4GuiQsigQu`.

Anforderungen der Content Delivery API, die für diese Abfrage gelten:

- `content_type` ist erforderlich, wann immer die Abfrage auf `fields` filtert.
- Der Gleichheitsfilter `'fields.slug': slug` funktioniert nicht bei Langtext-Feldern (API-Typ `Text`). Das Slug-Feld muss ein Kurztext-Feld sein (API-Typ `Symbol`).