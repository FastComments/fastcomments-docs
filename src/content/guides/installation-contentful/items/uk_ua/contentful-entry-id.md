Кожен запис Contentful має унікальний ідентифікатор у властивості `sys.id`. Системні властивості `sys` у Contentful не можна редагувати, тому ідентифікатор залишається незмінним, коли редактор змінює slug, заголовок чи будь-яке інше поле запису. Передача `sys.id` у FastComments як `urlId` зберігає прив'язку гілки коментарів запису до самого запису, навіть якщо зміниться його slug або структура URL сайту.

Приклади в цьому посібнику використовують JavaScript-бібліотеку Contentful, `contentful`, яка працює в Node.js та в браузері:

[inline-code-attrs-start title = 'Встановлення бібліотеки Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Наведений нижче модуль створює клієнт Content Delivery API та шукає запис блогу за його slug. Він передбачає наявність типу контенту з ідентифікатором `blogPost`, який має поле `slug`. Ідентифікатор простору (space ID) та токен доступу до Content Delivery API зчитуються зі змінних середовища.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` повертає колекцію, масив `items` якої містить знайдені записи. Кожен запис має об'єкт `sys`, який містить ідентифікатор, та об'єкт `fields` зі значеннями полів типу контенту. Для запису, повернутого вище, ідентифікатором гілки коментарів є `entry.sys.id`, наприклад `5PeGS2SoZGSa4GuiQsigQu`.

Вимоги Content Delivery API, що стосуються цього запиту:

- `content_type` є обов'язковим щоразу, коли запит фільтрує за `fields`.
- Фільтр рівності `'fields.slug': slug` не працює з полями довгого тексту (тип API `Text`). Поле slug має бути полем короткого тексту (тип API `Symbol`).