[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот маршрут обеспечивает удаление одного SSO-пользователя по его id.

Обратите внимание, что повторная загрузка виджета комментариев с данными этого пользователя просто бесшовно пересоздаст его.

Удаление комментариев пользователя возможно через параметр запроса `deleteComments`. Обратите внимание, что если он равен true:

1. Все комментарии пользователя будут удалены в реальном времени.
2. Все __дочерние__ (теперь осиротевшие) комментарии будут удалены или анонимизированы в зависимости от конфигурации страницы, связанной с каждым комментарием. Например, если режим удаления ветки — "anonymize", то ответы останутся, а комментарии пользователя будут анонимизированы. Это применяется только когда `commentDeleteMode` равен `Remove` (значение по умолчанию).
3. `creditsCost` становится `2`.

### Анонимизированные комментарии

Вы можете сохранить комментарии пользователя, но просто анонимизировать их, установив `commentDeleteMode=1`.

Если комментарии пользователя анонимизированы, то следующие значения устанавливаются в null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` и `isDeletedUser` устанавливаются в `true`.

При отображении виджет комментариев будет использовать `DELETED_USER_PLACEHOLDER` (по умолчанию: "[deleted]") для имени пользователя и `DELETED_CONTENT_PLACEHOLDER` для комментария. Их можно настроить через интерфейс настройки виджета.

### Примеры

[inline-code-attrs-start title = 'Пример удаления SSOUser с помощью cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса удаления SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // по умолчанию
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** Вы можете установить true, чтобы также удалить комментарии пользователя. Это удвоит стоимость в кредитах. **/
    deleteComments?: 'true' | 'false'
    /** Вы можете установить это по желанию, чтобы определить, как обрабатывать комментарии пользователя. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа удаления SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Включается при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Включается при ошибке. **/
    reason?: string
    user?: SSOUser; // При успехе мы возвращаем удалённого пользователя.
}
[inline-code-end]