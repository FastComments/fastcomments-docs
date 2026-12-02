Логическое поле в типе контента позволяет редакторам отключать комментарии для отдельных записей. Фронтенд читает это поле и отображает виджет только тогда, когда комментарии включены.

#### Добавление поля в Content-Type Builder

Content-Type Builder доступен только когда Strapi запущен в режиме разработки.

1. Откройте Content-Type Builder и выберите тип коллекции, например Article.
2. Нажмите Add another field и выберите Boolean.
3. Введите `commentsEnabled` в качестве имени. В расширенных настройках установите значение по умолчанию `true`.
4. Нажмите Finish, затем Save.

Content-Type Builder записывает поле в файл `schema.json` типа контента, например `src/api/article/content-types/article/schema.json`. Атрибут также можно добавить в этот файл напрямую:

[inline-code-attrs-start title = 'Атрибут в schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Проверка поля во фронтенде

REST API возвращает это поле вместе с остальными полями записи. На странице Next.js из Шага 2 отображайте компонент `FastComments` только тогда, когда поле не равно `false`:

[inline-code-attrs-start title = 'Условный рендеринг'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Если вы вошли в FastComments, приведённый выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Проверка использует `!== false`, чтобы записи без значения этого поля, например созданные до добавления поля, по-прежнему показывали комментарии.

Скрытие виджета не удаляет существующие комментарии записи. Они снова отображаются, когда поле возвращается в значение `true`.