Booleovo polje na tipu dokumenta omogućuje urednicima da isključe komentare za pojedinačne dokumente. Frontend čita polje i renderira widget samo kada su komentari omogućeni.

#### Dodavanje polja u shemu

Dodajte polje `commentsEnabled` u shemu tipa dokumenta u svom Studio projektu:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // postojeća polja poput title i slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` postavlja polje na `true` za dokumente stvorene u Studiju nakon dodavanja polja. Postojeći dokumenti ne sadrže ključ `commentsEnabled` dok ga urednik ne postavi, a GROQ vraća `null` za nedostajući ključ.

#### Provjera polja u frontendu

Dodajte polje u GROQ projekciju:

[inline-code-attrs-start title = 'GROQ upit'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

U Next.js stranici iz koraka 2 renderirajte komponentu `FastComments` samo kada polje nije `false`:

[inline-code-attrs-start title = 'Uvjetno renderiranje'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Inače, zamijenite `demo` svojim tenant ID-om.

Provjera koristi `!== false` kako dokumenti bez vrijednosti za polje i dalje prikazuju komentare. Da biste umjesto toga sakrili komentare na dokumentima bez vrijednosti, koristite `post.commentsEnabled === true`.

Sakrivanje widgeta ne briše postojeće komentare dokumenta. Ponovno se prikazuju kada se polje postavi natrag na `true`.