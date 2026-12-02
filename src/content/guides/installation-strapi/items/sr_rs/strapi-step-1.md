У Страпи 5 (Strapi 5), документ обједињује нацрт (draft) и објављену верзију уноса за сваки локал, а REST API идентификује документ преко његовог `documentId`. Коришћење `documentId` као FastComments ID нити чува коментаре везане за унос када се промени његов slug, наслов или URL.

Фронтенд обично учитава унос преко његовог slug-а. Примери у овом водичу користе collection type са plural API ID `articles` и поље `slug`. Замените их називима вашег сопственог типа садржаја и поља.

[inline-code-attrs-start title = 'Проналажење уноса по slug-у'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Одговор садржи одговарајуће уносе у низу `data`. Сваки унос укључује свој `documentId`:

[inline-code-attrs-start title = 'Одговор'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Користите `data[0].documentId` као ID нити. Не користите нумерички `id`: у Страпи 5 он се разликује између локала истог документа.

#### Приступ REST API-ју

Типови садржаја су подразумевано приватни. Да бисте омогућили фронтенду да чита уносе, урадите једно од следећег:

- У админ панелу, отворите Users & Permissions plugin > Roles, уредите Public улогу, омогућите акцију `find` за тип садржаја и кликните Save.
- Направите Read-only токен у Settings > Global settings > API Tokens и пошаљите га у заглављу `Authorization: Bearer <token>`. Токен шаљите само из серверског кода како не би био изложен прегледачима.

#### Објављени садржај и локали

REST API враћа објављену верзију докумената осим ако захтев не постави `status=draft`. `documentId` је исти за нацрт и објављену верзију.

Сви локали документа деле исти `documentId`, тако да сваки локал уноса приказује исту нит коментара. Да бисте задржали засебну нит по локалу, комбинујте две вредности, на пример `documentId + '-' + locale`.

#### Страпи 4

У Страпи 4, REST API одговор не укључује `documentId`. Сваки унос има нумерички `id`, а његова поља су угнежђена под `attributes`. Користите `data[0].id` као ID нити и читајте поља из `data[0].attributes`.