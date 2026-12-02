В Strapi 5 документ объединяет черновую и опубликованную версии записи для каждой локали, а REST API идентифицирует документ по его `documentId`. Использование `documentId` в качестве ID треда FastComments сохраняет привязку комментариев к записи при изменении её slug, заголовка или URL.

Фронтенд обычно загружает запись по её slug. В примерах этого руководства используется коллекционный тип с множественным API ID `articles` и полем `slug`. Замените их на названия вашего собственного типа контента и поля.

[inline-code-attrs-start title = 'Поиск записи по slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

Ответ содержит найденные записи в массиве `data`. Каждая запись включает свой `documentId`:

[inline-code-attrs-start title = 'Ответ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Используйте `data[0].documentId` в качестве ID треда. Не используйте числовой `id`: в Strapi 5 он различается для локалей одного и того же документа.

#### Доступ к REST API

Типы контента по умолчанию закрыты. Чтобы разрешить фронтенду читать записи, выполните одно из следующих действий:

- В админ-панели откройте Users & Permissions plugin > Roles, отредактируйте роль Public, включите действие `find` для типа контента и нажмите Save.
- Создайте токен Read-only в Settings > Global settings > API Tokens и передавайте его в заголовке `Authorization: Bearer <token>`. Отправляйте токен только из серверного кода, чтобы он не был доступен браузерам.

#### Опубликованный контент и локали

REST API возвращает опубликованную версию документов, если в запросе не указан `status=draft`. `documentId` одинаков для черновой и опубликованной версий.

Все локали документа имеют один `documentId`, поэтому каждая локаль записи показывает один и тот же тред комментариев. Чтобы иметь отдельный тред для каждой локали, объедините два значения, например `documentId + '-' + locale`.

#### Strapi 4

В Strapi 4 ответ REST API не содержит `documentId`. Каждая запись имеет числовой `id`, а её поля вложены в `attributes`. Используйте `data[0].id` в качестве ID треда и читайте поля из `data[0].attributes`.