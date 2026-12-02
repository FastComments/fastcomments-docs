Vsak Sanity dokument ima `_id`, tega ID pa po ustvarjanju dokumenta ni mogoče spremeniti. Uporaba `_id` kot ID niti FastComments ohrani komentarje povezane z dokumentom, tudi če se spremeni njegov slug, naslov ali URL.

Frontend običajno naloži dokument po njegovem slugu. Primeri v tem vodiču uporabljajo vrsto dokumenta z imenom `post` s poljem `slug`. Zamenjajte jih z imeni svoje vrste dokumenta in polja.

Ustvarite odjemalca z `@sanity/client`, na primer v `sanity/client.ts`. Zamenjajte ID projekta in dataset z vrednostmi vašega Sanity projekta:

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

Poiščite dokument po slugu in z GROQ izberite njegov `_id`:

[inline-code-attrs-start title = 'Pridobivanje objave po slugu'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Osnutki in objavljeni `_id`

Sanity neobjavljen osnutek shrani kot ločen dokument, katerega ID je objavljeni ID s predpono `drafts.`, na primer `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` objavljenega dokumenta nima predpone. Frontend mora uporabiti objavljeni `_id`, tako da osnutek in objavljena stran prikazujeta isto nit.

- Z API različico `2025-02-19` in novejšimi poizvedbe privzeto uporabljajo perspektivo `published` in vračajo samo objavljene dokumente, zato `_id` nima predpone.
- S perspektivo `drafts`, ki se uporablja za predoglede, je `_id` objavljeni ID, ID osnutka pa je v `_originalId`.
- S perspektivo `raw`, ki je privzeta za API različice pred `2025-02-19`, lahko overjena poizvedba vrne osnutke skupaj z objavljenimi dokumenti. Nastavite `perspective: 'published'` v `createClient` ali odstranite predpono `drafts.` iz `_id`, preden ga posredujete FastComments.