Svaki Sanity dokument ima `_id`, i ID se ne može mijenjati nakon što je dokument stvoren. Korištenje `_id` kao FastComments thread ID-a održava komentare vezane uz dokument kada se njegov slug, naslov ili URL promijene.

Frontend obično učitava dokument prema njegovom slugu. Primjeri u ovom vodiču koriste tip dokumenta nazvan `post` s poljem `slug`. Zamijenite ih nazivima vlastitog tipa dokumenta i polja.

Stvorite klijenta s `@sanity/client`, na primjer u `sanity/client.ts`. Zamijenite project ID i dataset vrijednostima vašeg Sanity projekta:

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

Dohvatite dokument prema slugu i odaberite njegov `_id` pomoću GROQ-a:

[inline-code-attrs-start title = 'Dohvat objave prema slugu'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Nacrti i objavljeni `_id`

Sanity sprema neobjavljeni nacrt kao zasebni dokument čiji je ID objavljeni ID s prefiksom `drafts.`, na primjer `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` objavljenog dokumenta nema prefiks. Frontend mora koristiti objavljeni `_id` kako nacrt i objavljena stranica prikazuju isti thread.

- S API verzijom `2025-02-19` i novijom, upiti prema zadanim postavkama koriste `published` perspektivu i vraćaju samo objavljene dokumente, pa `_id` nema prefiks.
- S `drafts` perspektivom, koja se koristi za preglede, `_id` je objavljeni ID, a ID nacrta nalazi se u `_originalId`.
- S `raw` perspektivom, koja je zadana za API verzije prije `2025-02-19`, autentificirani upit može vraćati nacrte zajedno s objavljenim dokumentima. Postavite `perspective: 'published'` u `createClient`, ili uklonite prefiks `drafts.` iz `_id` prije nego što ga proslijedite FastCommentsu.