Всеки запис в Contentful има уникален ID в свойството си `sys.id`. Свойствата `sys` на Contentful не могат да се редактират, така че ID-то остава същото, когато редактор промени slug-а, заглавието или друго поле на записа. Предаването на `sys.id` към FastComments като `urlId` поддържа нишката с коментари на записа свързана към записа, когато неговият slug или URL структурата на сайта се променят.

Примерите в това ръководство използват JavaScript библиотеката на Contentful, `contentful`, която работи в Node.js и в браузъра:

[inline-code-attrs-start title = 'Инсталиране на библиотеката Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

Следният модул създава клиент за Content Delivery API и намира запис на блог пост по неговия slug. Той предполага съществуването на тип съдържание с ID `blogPost`, който има поле `slug`. Space ID-то и токенът за достъп до Content Delivery API се четат от променливи на средата.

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

`getEntries` връща колекция, чийто масив `items` съдържа съответстващите записи. Всеки запис има обект `sys`, който съдържа ID-то, и обект `fields` със стойностите на полетата на типа съдържание. За записа, върнат по-горе, ID-то на нишката с коментари е `entry.sys.id`, например `5PeGS2SoZGSa4GuiQsigQu`.

Изисквания на Content Delivery API, които се отнасят за тази заявка:

- `content_type` е задължителен, когато заявката филтрира по `fields`.
- Филтърът за равенство `'fields.slug': slug` не работи върху полета с дълъг текст (API тип `Text`). Полето slug трябва да е поле с кратък текст (API тип `Symbol`).