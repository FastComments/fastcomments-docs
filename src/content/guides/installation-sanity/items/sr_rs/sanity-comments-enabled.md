Булово поље на типу документа омогућава уредницима да искључе коментаре за појединачне документе. Фронтенд чита поље и приказује виџет само када су коментари омогућени.

#### Додајте поље у шему

Додајте поље `commentsEnabled` у шему типа документа у вашем Studio пројекту:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // постојећа поља као што су title и slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` поставља поље на `true` за документе креиране у Studio-у након што је поље додато. Постојећи документи не садрже кључ `commentsEnabled` све док га уредник не постави, а GROQ враћа `null` за недостајући кључ.

#### Проверите поље у фронтенду

Додајте поље у GROQ пројекцију:

[inline-code-attrs-start title = 'GROQ упит'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

У Next.js страници из Корака 2, приказујте компоненту `FastComments` само када поље није `false`:

[inline-code-attrs-start title = 'Условни приказ'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Ако сте пријављени на FastComments, горњи исечак садржи ваш tenant ID. У супротном, замените `demo` вашим tenant ID-јем.

Провера користи `!== false` тако да документи без вредности за поље и даље приказују коментаре. Да бисте уместо тога сакрили коментаре на документима без вредности, користите `post.commentsEnabled === true`.

Сакривање виџета не брише постојеће коментаре документа. Они се поново приказују када се поље врати на `true`.