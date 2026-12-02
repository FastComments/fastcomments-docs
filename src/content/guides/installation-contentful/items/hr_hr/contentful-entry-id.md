Svaki Contentful unos ima jedinstveni ID u svom svojstvu `sys.id`. Contentfulova `sys` svojstva ne mogu se uređivati, pa ID ostaje isti kada urednik promijeni slug, naslov ili bilo koje drugo polje unosa. Prosljeđivanje `sys.id` u FastComments kao `urlId` održava nit komentara unosa vezanom uz unos kada se promijeni njegov slug ili struktura URL-a stranice.

Primjeri u ovom vodiču koriste Contentfulovu JavaScript biblioteku, `contentful`, koja radi u Node.js-u i u pregledniku:

[inline-code-attrs-start title = 'Instalirajte Contentful biblioteku'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Sljedeći modul kreira klijenta za Content Delivery API i traži unos blog posta po njegovom slugu. Pretpostavlja tip sadržaja s ID-om `blogPost` koji ima polje `slug`. ID prostora i pristupni token za Content Delivery API čitaju se iz varijabli okruženja.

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

`getEntries` vraća kolekciju čiji niz `items` sadrži odgovarajuće unose. Svaki unos ima `sys` objekt, koji sadrži ID, te `fields` objekt s vrijednostima polja tipa sadržaja. Za gore vraćeni unos, ID niti komentara je `entry.sys.id`, na primjer `5PeGS2SoZGSa4GuiQsigQu`.

Zahtjevi Content Delivery API-ja koji se odnose na ovaj upit:

- `content_type` je obavezan kad god upit filtrira po `fields`.
- Filter jednakosti `'fields.slug': slug` ne radi na dugim tekstualnim poljima (API tip `Text`). Polje slug mora biti kratko tekstualno polje (API tip `Symbol`).