Elk Sanity-document heeft een `_id`, en de ID kan niet worden gewijzigd nadat het document is aangemaakt. Door de `_id` als FastComments thread ID te gebruiken, blijven reacties aan het document gekoppeld wanneer de slug, titel of URL ervan verandert.

De frontend laadt een document meestal via de slug. De voorbeelden in deze handleiding gebruiken een documenttype genaamd `post` met een `slug`-veld. Vervang deze door de namen van je eigen documenttype en veld.

Maak een client aan met `@sanity/client`, bijvoorbeeld in `sanity/client.ts`. Vervang het project ID en de dataset door de waarden van je Sanity-project:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Zoek het document op via de slug en selecteer de `_id` met GROQ:

[inline-code-attrs-start title = 'Een Post ophalen op Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Concepten en de gepubliceerde `_id`

Sanity slaat een ongepubliceerd concept op als een apart document waarvan de ID de gepubliceerde ID is met het `drafts.`-prefix, bijvoorbeeld `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. De `_id` van het gepubliceerde document heeft geen prefix. De frontend moet de gepubliceerde `_id` gebruiken zodat het concept en de gepubliceerde pagina dezelfde thread tonen.

- Met API-versie `2025-02-19` en later gebruiken queries standaard de `published`-perspectief en retourneren ze alleen gepubliceerde documenten, dus `_id` heeft geen prefix.
- Met het `drafts`-perspectief, dat wordt gebruikt voor previews, is `_id` de gepubliceerde ID en staat het concept-ID in `_originalId`.
- Met het `raw`-perspectief, dat de standaard is voor API-versies vóór `2025-02-19`, kan een geauthenticeerde query conceptdocumenten naast gepubliceerde retourneren. Stel `perspective: 'published'` in bij `createClient`, of verwijder het `drafts.`-prefix van `_id` voordat je het aan FastComments doorgeeft.