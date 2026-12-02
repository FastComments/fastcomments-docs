Svaki Contentful unos ima jedinstveni ID u svojstvu `sys.id`. Contentful-ova `sys` svojstva ne mogu se menjati, tako da ID ostaje isti kada urednik promeni slug, naslov ili bilo koje drugo polje unosa. Prosleđivanje `sys.id` FastComments-u kao `urlId` održava nit komentara unosa vezanom za unos kada se promeni njegov slug ili URL struktura sajta.

Primeri u ovom vodiču koriste Contentful-ovu JavaScript biblioteku, `contentful`, koja radi u Node.js-u i u pregledaču:

[inline-code-attrs-start title = 'Instalirajte Contentful biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Sledeći modul kreira klijenta za Content Delivery API i traži unos blog posta po njegovom slug-u. Pretpostavlja tip sadržaja sa ID-jem `blogPost` koji ima polje `slug`. Space ID i token za pristup Content Delivery API-ju čitaju se iz promenljivih okruženja.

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

`getEntries` vraća kolekciju čiji niz `items` sadrži odgovarajuće unose. Svaki unos ima `sys` objekat, koji sadrži ID, i `fields` objekat sa vrednostima polja tipa sadržaja. Za unos vraćen gore, ID niti komentara je `entry.sys.id`, na primer `5PeGS2SoZGSa4GuiQsigQu`.

Zahtevi Content Delivery API-ja koji se odnose na ovaj upit:

- `content_type` je obavezan kad god upit filtrira po `fields`.
- Filter jednakosti `'fields.slug': slug` ne radi na poljima dugog teksta (API tip `Text`). Polje slug mora biti polje kratkog teksta (API tip `Symbol`).