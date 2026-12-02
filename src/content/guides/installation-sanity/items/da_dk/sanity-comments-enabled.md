Et boolesk felt på dokumenttypen giver redaktører mulighed for at slå kommentarer fra for individuelle dokumenter. Frontenden læser feltet og renderer kun widgetten, når kommentarer er aktiveret.

#### Tilføj feltet til skemaet

Tilføj et `commentsEnabled`-felt til dokumenttypens skema i dit Studio-projekt:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // eksisterende felter såsom title og slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` sætter feltet til `true` på dokumenter, der oprettes i Studio, efter feltet er tilføjet. Eksisterende dokumenter indeholder ikke `commentsEnabled`-nøglen, før en redaktør sætter feltet, og GROQ returnerer `null` for den manglende nøgle.

#### Tjek feltet i frontenden

Tilføj feltet til GROQ-projektionen:

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

I Next.js-siden fra Trin 2, render `FastComments`-komponenten kun, når feltet ikke er `false`:

[inline-code-attrs-start title = 'Betinget rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Hvis du er logget ind på FastComments, indeholder kodestykket ovenfor dit tenant-ID. Ellers skal du erstatte `demo` med dit tenant-ID.

Tjekket bruger `!== false`, så dokumenter uden en værdi for feltet stadig viser kommentarer. For i stedet at skjule kommentarer på dokumenter uden en værdi, brug `post.commentsEnabled === true`.

At skjule widgetten sletter ikke dokumentets eksisterende kommentarer. De vises igen, når feltet sættes tilbage til `true`.