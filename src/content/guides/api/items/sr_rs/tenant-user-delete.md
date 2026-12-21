[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Ова рута омогућава уклањање `TenantUser` објекта по id-у.

Брисање коментара корисника је могуће преко `deleteComments` query параметра. Имајте у виду да ако је ово тачно:

1. Сви коментари корисника биће обрисани уживо.
2. Сви __child__ (сада сирочад) коментари биће обрисани или анонимизовани на основу конфигурације странице повезане са сваким коментаром. На пример, ако је режим брисања нити „anonymize", онда ће одговори остати, а коментари корисника биће анонимизовани. Ово важи само када је `commentDeleteMode` `Remove` (подразумевана вредност).
3. `creditsCost` постаје `10`.

### Анонимизовани коментари

Можете задржати коментаре корисника, али их једноставно анонимизовати постављањем `commentDeleteMode=1`.

Ако су коментари корисника анонимизовани, следеће вредности се постављају на null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` и `isDeletedUser` се постављају на `true`.

При приказивању, виџет за коментаре ће користити `DELETED_USER_PLACEHOLDER` (подразумевано: "[deleted]") за име корисника и `DELETED_CONTENT_PLACEHOLDER` за коментар. Ово може бити прилагођено преко Widget Customization UI-а.

### Примери

[inline-code-attrs-start title = 'Пример cURL захтева за уклањање TenantUser-а'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за уклањање TenantUser-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за уклањање TenantUser-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]