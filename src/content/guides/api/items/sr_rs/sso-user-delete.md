[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ова рута омогућава брисање једног SSO корисника према његовом id-у.

Имајте у виду да ће поновно учитавање виџета за коментаре са payload-ом за овог корисника једноставно поново креирати корисника без прекида.

Брисање коментара корисника је могуће преко `deleteComments` query параметра. Имајте у виду да ако је ово true:

1. Сви коментари корисника биће обрисани уживо.
2. Сви __child__ (сада сиромашни) коментари биће обрисани или анонимизирани на основу конфигурације странице повезане са сваким коментаром. На пример, ако је режим брисања нити "anonymize", одговори ће остати, а коментари корисника биће анонимизирани. Ово важи само када је `commentDeleteMode` `Remove` (подразумевана вредност).
3. `creditsCost` постаје `2`.

### Анонимизирани коментари

Можете задржати коментаре корисника, али их једноставно анонимизирати постављањем `commentDeleteMode=1`.

Ако су коментари корисника анонимизирани, следеће вредности се постављају на null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` и `isDeletedUser` се постављају на `true`.

Приликом приказивања, виџет за коментаре ће користити `DELETED_USER_PLACEHOLDER` (подразумевано: "[deleted]") за име корисника и `DELETED_CONTENT_PLACEHOLDER` за коментар. Ово се може прилагодити преко Widget Customization UI-а.

### Примери

[inline-code-attrs-start title = 'Пример cURL захтева за брисање SSOUser-а'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за брисање SSOUser-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за брисање SSOUser-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]