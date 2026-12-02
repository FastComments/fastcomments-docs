Svaki Sanity dokument ima `_id`, i ID se ne može menjati nakon što je dokument kreiran. Korišćenje `_id` kao FastComments thread ID-a održava komentare vezane za dokument kada se njegov slug, naslov ili URL promene.

Frontend obično učitava dokument po njegovom slug-u. Primeri u ovom vodiču koriste tip dokumenta nazvan `post` sa poljem `slug`. Zamenite ih imenima vašeg sopstvenog tipa dokumenta i polja.

Kreirajte klijent sa `@sanity/client`, na primer u `sanity/client.ts`. Zamenite project ID i dataset vrednostima vašeg Sanity projekta:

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

Pretražite dokument po slug-u i izaberite njegov `_id` pomoću GROQ-a:

[inline-code-attrs-start title = 'Dohvatanje posta po slug-u'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Nacrti i objavljeni `_id`

Sanity čuva neobjavljeni nacrt kao poseban dokument čiji je ID objavljeni ID sa prefiksom `drafts.`, na primer `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` objavljenog dokumenta nema prefiks. Frontend mora koristiti objavljeni `_id` kako bi nacrt i objavljena stranica prikazivali isti thread.

- Sa API verzijom `2025-02-19` i novijom, upiti podrazumevano koriste `published` perspektivu i vraćaju samo objavljene dokumente, tako da `_id` nema prefiks.
- Sa `drafts` perspektivom, koja se koristi za preglede, `_id` je objavljeni ID, a ID nacrta se nalazi u `_originalId`.
- Sa `raw` perspektivom, koja je podrazumevana za API verzije pre `2025-02-19`, autentifikovani upit može vraćati nacrte zajedno sa objavljenim dokumentima. Postavite `perspective: 'published'` u `createClient`, ili uklonite prefiks `drafts.` iz `_id` pre nego što ga prosledite FastComments-u.