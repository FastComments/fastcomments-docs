Булево поле в типа съдържание позволява на редакторите да изключват коментарите за отделни записи. Фронтендът чете полето и визуализира уиджета само когато коментарите са активирани.

#### Добавяне на полето в Content-Type Builder

Content-Type Builder е достъпен само когато Strapi работи в режим на разработка.

1. Отворете Content-Type Builder и изберете типа колекция, например Article.
2. Кликнете Add another field и изберете Boolean.
3. Въведете `commentsEnabled` като име. В разширените настройки задайте стойността по подразбиране на `true`.
4. Кликнете Finish, след което кликнете Save.

Content-Type Builder записва полето във файла `schema.json` на типа съдържание, например `src/api/article/content-types/article/schema.json`. Атрибутът може да бъде добавен и директно към този файл:

[inline-code-attrs-start title = 'Атрибут в schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Проверка на полето във фронтенда

REST API връща полето заедно с останалите полета на записа. В Next.js страницата от Стъпка 2 визуализирайте компонента `FastComments` само когато полето не е `false`:

[inline-code-attrs-start title = 'Условно визуализиране'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Ако сте влезли във FastComments, фрагментът по-горе съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Проверката използва `!== false`, така че записи без стойност за полето, например записи, създадени преди добавянето на полето, все пак да показват коментари.

Скриването на уиджета не изтрива съществуващите коментари на записа. Те се показват отново, когато полето бъде зададено обратно на `true`.