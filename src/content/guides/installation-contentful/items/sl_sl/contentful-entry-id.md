Vsak vnos v Contentful ima enolični ID v lastnosti `sys.id`. Lastnosti `sys` v Contentfulu ni mogoče urejati, zato ID ostane enak, tudi ko urednik spremeni slug, naslov ali katero koli drugo polje vnosa. Če podate `sys.id` FastCommentsu kot `urlId`, ostane niti komentarjev vnosa povezana z vnosom, tudi ko se spremeni njegov slug ali struktura URL-jev spletnega mesta.

Primeri v tem vodiču uporabljajo JavaScript knjižnico Contentful, `contentful`, ki deluje v Node.js in v brskalniku:

[inline-code-attrs-start title = 'Namestitev knjižnice Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Naslednji modul ustvari odjemalca Content Delivery API in poišče vnos blog objave po njenem slugu. Predpostavlja vrsto vsebine z ID `blogPost`, ki ima polje `slug`. ID prostora in žeton za dostop do Content Delivery API se prebereta iz okoljskih spremenljivk.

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

`getEntries` vrne zbirko, katere polje `items` vsebuje ujemajoče vnose. Vsak vnos ima objekt `sys`, ki vsebuje ID, in objekt `fields` z vrednostmi polj vrste vsebine. Za vnos, vrnjen zgoraj, je ID niti komentarjev `entry.sys.id`, na primer `5PeGS2SoZGSa4GuiQsigQu`.

Zahteve Content Delivery API, ki veljajo za to poizvedbo:

- `content_type` je obvezen, kadar kadar poizvedba filtrira po `fields`.
- Enakostni filter `'fields.slug': slug` ne deluje na poljih dolgega besedila (API vrsta `Text`). Polje slug mora biti polje kratkega besedila (API vrsta `Symbol`).