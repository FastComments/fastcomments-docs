Логическое поле в типе документа позволяет редакторам отключать комментарии для отдельных документов. Фронтенд читает это поле и отображает виджет только тогда, когда комментарии включены.

#### Добавьте поле в схему

Добавьте поле `commentsEnabled` в схему типа документа в вашем проекте Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // существующие поля, такие как title и slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` устанавливает значение поля в `true` для документов, созданных в Studio после добавления поля. Существующие документы не содержат ключ `commentsEnabled`, пока редактор не задаст значение поля, и GROQ возвращает `null` для отсутствующего ключа.

#### Проверьте поле на фронтенде

Добавьте поле в GROQ-проекцию:

[inline-code-attrs-start title = 'GROQ-запрос'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

На странице Next.js из Шага 2 отображайте компонент `FastComments` только тогда, когда значение поля не равно `false`:

[inline-code-attrs-start title = 'Условный рендеринг'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Если вы вошли в FastComments, приведённый выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Проверка использует `!== false`, чтобы документы без значения для этого поля по-прежнему показывали комментарии. Чтобы вместо этого скрывать комментарии на документах без значения, используйте `post.commentsEnabled === true`.

Скрытие виджета не удаляет существующие комментарии документа. Они снова отображаются, когда значение поля возвращается в `true`.