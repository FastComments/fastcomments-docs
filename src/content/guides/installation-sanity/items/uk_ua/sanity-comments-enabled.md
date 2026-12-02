Логічне поле в типі документа дозволяє редакторам вимикати коментарі для окремих документів. Фронтенд зчитує це поле та рендерить віджет лише тоді, коли коментарі увімкнені.

#### Додайте поле до схеми

Додайте поле `commentsEnabled` до схеми типу документа у вашому проєкті Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // наявні поля, як-от title та slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` встановлює значення поля `true` для документів, створених у Studio після додавання поля. Наявні документи не містять ключа `commentsEnabled`, доки редактор не встановить значення поля, а GROQ повертає `null` для відсутнього ключа.

#### Перевірте поле на фронтенді

Додайте поле до GROQ-проєкції:

[inline-code-attrs-start title = 'GROQ-запит'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

На сторінці Next.js з Кроку 2 рендеріть компонент `FastComments` лише тоді, коли значення поля не `false`:

[inline-code-attrs-start title = 'Умовний рендеринг'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Якщо ви увійшли в FastComments, наведений вище фрагмент містить ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Перевірка використовує `!== false`, щоб документи без значення для поля все ще показували коментарі. Щоб замість цього приховати коментарі для документів без значення, використовуйте `post.commentsEnabled === true`.

Приховування віджета не видаляє наявні коментарі документа. Вони знову відображаються, коли значення поля знову встановлено на `true`.