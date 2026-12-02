Булево поле в типа документ позволява на редакторите да изключват коментарите за отделни документи. Фронтендът прочита полето и рендира уиджета само когато коментарите са активирани.

#### Добавяне на полето към схемата

Добавете поле `commentsEnabled` към схемата на типа документ в проекта си Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // съществуващи полета като title и slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` задава полето на `true` за документи, създадени в Studio след добавянето на полето. Съществуващите документи не съдържат ключа `commentsEnabled`, докато редактор не зададе полето, а GROQ връща `null` за липсващия ключ.

#### Проверка на полето във фронтенда

Добавете полето към GROQ проекцията:

[inline-code-attrs-start title = 'GROQ заявка'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

В страницата Next.js от Стъпка 2 рендирайте компонента `FastComments` само когато полето не е `false`:

[inline-code-attrs-start title = 'Условно рендиране'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Ако сте влезли в FastComments, фрагментът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Проверката използва `!== false`, така че документите без стойност за полето все пак показват коментари. За да скриете коментарите на документи без стойност вместо това, използвайте `post.commentsEnabled === true`.

Скриването на уиджета не изтрива съществуващите коментари на документа. Те се показват отново, когато полето бъде зададено обратно на `true`.