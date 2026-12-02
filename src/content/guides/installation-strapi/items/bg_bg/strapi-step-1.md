В Strapi 5 документът обединява черновата и публикуваната версия на запис за всеки език, а REST API идентифицира документа чрез неговия `documentId`. Използването на `documentId` като ID на нишката в FastComments запазва коментарите свързани със записа, когато неговият slug, заглавие или URL се променят.

Фронтендът обикновено зарежда запис по неговия slug. Примерите в това ръководство използват колекционен тип с множествено API ID `articles` и поле `slug`. Заменете ги с имената на вашия собстен тип съдържание и поле.

[inline-code-attrs-start title = 'Намиране на запис по slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Отговорът съдържа съответстващите записи в масива `data`. Всеки запис включва своя `documentId`:

[inline-code-attrs-start title = 'Отговор'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Използвайте `data[0].documentId` като ID на нишката. Не използвайте числовото `id`: в Strapi 5 то се различава между езиците на един и същ документ.

#### Достъп до REST API

Типовете съдържание са частни по подразбиране. За да позволите на фронтенда да чете записи, направете едно от следните неща:

- В административния панел отворете Users & Permissions plugin > Roles, редактирайте ролята Public, активирайте действието `find` за типа съдържание и натиснете Save.
- Създайте Read-only токен в Settings > Global settings > API Tokens и го изпращайте в хедъра `Authorization: Bearer <token>`. Изпращайте токена само от сървърен код, за да не бъде изложен пред браузърите.

#### Публикувано съдържание и езици

REST API връща публикуваната версия на документите, освен ако заявката не зададе `status=draft`. `documentId` е един и същ за черновата и публикуваната версия.

Всички езици на документ споделят един `documentId`, така че всеки език на запис показва една и съща нишка с коментари. За да имате отделна нишка за всеки език, комбинирайте двете стойности, например `documentId + '-' + locale`.

#### Strapi 4

В Strapi 4 отговорът от REST API не включва `documentId`. Всеки запис има числово `id`, а полетата му са вложени под `attributes`. Използвайте `data[0].id` като ID на нишката и четете полетата от `data[0].attributes`.