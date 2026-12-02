Każdy dokument Sanity ma `_id`, a identyfikator nie może zostać zmieniony po utworzeniu dokumentu. Użycie `_id` jako identyfikatora wątku FastComments sprawia, że komentarze pozostają przypisane do dokumentu, gdy zmienia się jego slug, tytuł lub URL.

Frontend zwykle ładuje dokument po jego slugu. Przykłady w tym przewodniku używają typu dokumentu o nazwie `post` z polem `slug`. Zastąp je nazwami własnego typu dokumentu i pola.

Utwórz klienta za pomocą `@sanity/client`, na przykład w `sanity/client.ts`. Zastąp identyfikator projektu i dataset wartościami swojego projektu Sanity:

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

Zapytaj o dokument po slugu i wybierz jego `_id` za pomocą GROQ:

[inline-code-attrs-start title = 'Pobieranie wpisu po slugu'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Szkice i opublikowane `_id`

Sanity przechowuje nieopublikowany szkic jako osobny dokument, którego identyfikator to opublikowany identyfikator z prefiksem `drafts.`, na przykład `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. `_id` opublikowanego dokumentu nie ma prefiksu. Frontend musi używać opublikowanego `_id`, aby szkic i opublikowana strona wyświetlały ten sam wątek.

- W wersji API `2025-02-19` i późniejszych zapytania domyślnie używają perspektywy `published` i zwracają tylko opublikowane dokumenty, więc `_id` nie ma prefiksu.
- W perspektywie `drafts`, używanej do podglądów, `_id` to opublikowany identyfikator, a identyfikator szkicu znajduje się w `_originalId`.
- W perspektywie `raw`, która jest domyślna dla wersji API wcześniejszych niż `2025-02-19`, uwierzytelnione zapytanie może zwrócić dokumenty szkiców wraz z opublikowanymi. Ustaw `perspective: 'published'` w `createClient` lub usuń prefiks `drafts.` z `_id` przed przekazaniem go do FastComments.