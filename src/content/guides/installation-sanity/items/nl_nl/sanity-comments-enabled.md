Met een boolean-veld op het documenttype kunnen redacteurs reacties uitschakelen voor afzonderlijke documenten. De frontend leest het veld en rendert de widget alleen wanneer reacties zijn ingeschakeld.

#### Voeg het veld toe aan het schema

Voeg een `commentsEnabled`-veld toe aan het schema van het documenttype in je Studio-project:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // bestaande velden zoals title en slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` zet het veld op `true` voor documenten die in Studio worden aangemaakt nadat het veld is toegevoegd. Bestaande documenten bevatten de sleutel `commentsEnabled` niet totdat een redacteur het veld instelt, en GROQ geeft `null` terug voor de ontbrekende sleutel.

#### Controleer het veld in de frontend

Voeg het veld toe aan de GROQ-projectie:

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Render in de Next.js-pagina uit Stap 2 de `FastComments`-component alleen wanneer het veld niet `false` is:

[inline-code-attrs-start title = 'Conditionele rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant-ID. Vervang anders `demo` door je tenant-ID.

De controle gebruikt `!== false` zodat documenten zonder waarde voor het veld nog steeds reacties tonen. Om in plaats daarvan reacties te verbergen op documenten zonder waarde, gebruik je `post.commentsEnabled === true`.

Het verbergen van de widget verwijdert niet de bestaande reacties van het document. Deze worden weer getoond zodra het veld weer op `true` wordt gezet.