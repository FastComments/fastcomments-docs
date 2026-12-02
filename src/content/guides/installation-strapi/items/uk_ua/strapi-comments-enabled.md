Логічне (Boolean) поле в типі контенту дозволяє редакторам вимикати коментарі для окремих записів. Фронтенд зчитує це поле та відображає віджет лише тоді, коли коментарі увімкнені.

#### Додайте поле в Content-Type Builder

Content-Type Builder доступний лише тоді, коли Strapi працює в режимі розробки.

1. Відкрийте Content-Type Builder і виберіть тип колекції, наприклад Article.
2. Натисніть Add another field і виберіть Boolean.
3. Введіть `commentsEnabled` як назву. У розширених налаштуваннях встановіть значення за замовчуванням `true`.
4. Натисніть Finish, а потім Save.

Content-Type Builder записує поле у файл `schema.json` типу контенту, наприклад `src/api/article/content-types/article/schema.json`. Атрибут також можна додати безпосередньо до цього файлу:

[inline-code-attrs-start title = 'Атрибут у schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Перевірте поле на фронтенді

REST API повертає це поле разом з іншими полями запису. На сторінці Next.js з Кроку 2 відображайте компонент `FastComments` лише тоді, коли значення поля не `false`:

[inline-code-attrs-start title = 'Умовне відображення'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Якщо ви увійшли в FastComments, у наведеному вище фрагменті міститься ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Перевірка використовує `!== false`, щоб записи без значення для цього поля, наприклад записи, створені до додавання поля, все одно показували коментарі.

Приховування віджета не видаляє наявні коментарі запису. Вони знову будуть показані, коли значення поля буде знову встановлено на `true`.