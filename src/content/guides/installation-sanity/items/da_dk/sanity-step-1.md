Hvert Sanity-dokument har et `_id`, og ID'et kan ikke ændres, efter dokumentet er oprettet. Ved at bruge `_id` som FastComments-tråd-ID forbliver kommentarer knyttet til dokumentet, når dets slug, titel eller URL ændres.

Frontenden indlæser normalt et dokument via dets slug. Eksemplerne i denne guide bruger en dokumenttype ved navn `post` med et `slug`-felt. Erstat dem med navnene på din egen dokumenttype og dit felt.

Opret en klient med `@sanity/client`, for eksempel i `sanity/client.ts`. Erstat projekt-ID og dataset med værdierne fra dit Sanity-projekt:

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

Forespørg dokumentet via slug og vælg dets `_id` med GROQ:

[inline-code-attrs-start title = 'Hent et opslag efter slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Kladder og det publicerede `_id`

Sanity gemmer en upubliceret kladde som et separat dokument, hvis ID er det publicerede ID med præfikset `drafts.`, for eksempel `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. Det publicerede dokuments `_id` har intet præfiks. Frontenden skal bruge det publicerede `_id`, så kladden og den publicerede side viser samme tråd.

- Med API-version `2025-02-19` og senere bruger forespørgsler som standard `published`-perspektivet og returnerer kun publicerede dokumenter, så `_id` har intet præfiks.
- Med `drafts`-perspektivet, som bruges til forhåndsvisninger, er `_id` det publicerede ID, og kladde-ID'et findes i `_originalId`.
- Med `raw`-perspektivet, som er standard for API-versioner før `2025-02-19`, kan en autentificeret forespørgsel returnere kladde-dokumenter sammen med publicerede. Sæt `perspective: 'published'` i `createClient`, eller fjern `drafts.`-præfikset fra `_id`, før det sendes til FastComments.