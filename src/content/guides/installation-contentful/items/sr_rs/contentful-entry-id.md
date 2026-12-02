Сваки Contentful унос има јединствени ID у свом `sys.id` својству. Contentful-ова `sys` својства се не могу уређивати, тако да ID остаје исти када уредник промени slug, наслов или било које друго поље уноса. Прослеђивање `sys.id` у FastComments као `urlId` одржава нит коментара уноса везану за унос када се промени његов slug или URL структура сајта.

Примери у овом водичу користе Contentful-ову JavaScript библиотеку, `contentful`, која ради у Node.js-у и у прегледачу:

[inline-code-attrs-start title = 'Инсталирајте Contentful библиотеку'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Следећи модул креира клијента за Content Delivery API и тражи унос блог поста по његовом slug-у. Претпоставља тип садржаја са ID-јем `blogPost` који има поље `slug`. Space ID и токен приступа за Content Delivery API се читају из променљивих окружења.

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

`getEntries` враћа колекцију чији `items` низ садржи одговарајуће уносе. Сваки унос има `sys` објекат, који садржи ID, и `fields` објекат са вредностима поља типа садржаја. За унос враћен изнад, ID нити коментара је `entry.sys.id`, на пример `5PeGS2SoZGSa4GuiQsigQu`.

Захтеви Content Delivery API-ја који важе за овај упит:

- `content_type` је обавезан кад год упит филтрира по `fields`.
- Филтер једнакости `'fields.slug': slug` не ради на пољима дугог текста (API тип `Text`). Поље slug мора бити поље кратког текста (API тип `Symbol`).