У каждой записи Contentful есть уникальный идентификатор в свойстве `sys.id`. Свойства `sys` в Contentful нельзя редактировать, поэтому идентификатор остаётся неизменным, когда редактор меняет slug записи, заголовок или любое другое поле. Передача `sys.id` в FastComments в качестве `urlId` сохраняет привязку ветки комментариев записи к самой записи при изменении её slug или структуры URL сайта.

Примеры в этом руководстве используют JavaScript-библиотеку Contentful, `contentful`, которая работает в Node.js и в браузере:

[inline-code-attrs-start title = 'Установка библиотеки Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Следующий модуль создаёт клиент Content Delivery API и находит запись блога по её slug. Предполагается наличие типа контента с идентификатором `blogPost`, у которого есть поле `slug`. Идентификатор пространства (space ID) и токен доступа к Content Delivery API считываются из переменных окружения.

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

`getEntries` возвращает коллекцию, массив `items` которой содержит найденные записи. Каждая запись имеет объект `sys`, содержащий идентификатор, и объект `fields` со значениями полей типа контента. Для записи, возвращённой выше, идентификатором ветки комментариев является `entry.sys.id`, например `5PeGS2SoZGSa4GuiQsigQu`.

Требования Content Delivery API, применимые к этому запросу:

- `content_type` обязателен всегда, когда запрос фильтрует по `fields`.
- Фильтр равенства `'fields.slug': slug` не работает с полями длинного текста (тип API `Text`). Поле slug должно быть коротким текстовым полем (тип API `Symbol`).