Logičko polje na tipu dokumenta omogućava urednicima da isključe komentare za pojedinačne dokumente. Frontend čita polje i renderuje vidžet samo kada su komentari omogućeni.

#### Dodavanje polja u šemu

Dodajte polje `commentsEnabled` u šemu tipa dokumenta u vašem Studio projektu:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // postojeća polja kao što su title i slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` postavlja polje na `true` za dokumente kreirane u Studiju nakon dodavanja polja. Postojeći dokumenti ne sadrže ključ `commentsEnabled` dok ga urednik ne postavi, a GROQ vraća `null` za nedostajući ključ.

#### Provera polja u frontendu

Dodajte polje u GROQ projekciju:

[inline-code-attrs-start title = 'GROQ upit'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

U Next.js stranici iz Koraka 2, renderujte komponentu `FastComments` samo kada polje nije `false`:

[inline-code-attrs-start title = 'Uslovno renderovanje'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni u FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-jem.

Provera koristi `!== false` tako da dokumenti bez vrednosti za polje i dalje prikazuju komentare. Da biste umesto toga sakrili komentare na dokumentima bez vrednosti, koristite `post.commentsEnabled === true`.

Sakrivanje vidžeta ne briše postojeće komentare dokumenta. Oni se ponovo prikazuju kada se polje vrati na `true`.