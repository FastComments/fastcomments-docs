[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот маршрут позволяет обновить один объект `TenantUser`.

Обновление `TenantUser` имеет следующие ограничения:

- Значение `signUpDate` не может быть в будущем.
- Значение `locale` должно быть из списка [поддерживаемых локалей](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- Значение `username` должно быть уникальным на всём FastComments.com. Если это проблема, мы рекомендуем использовать SSO.
- Значение `email` должно быть уникальным на всём FastComments.com. Если это проблема, мы рекомендуем использовать SSO.
- Нельзя обновить `tenantId` пользователя.

Мы можем обновить `TenantUser` следующим образом:

[inline-code-attrs-start title = 'Пример cURL-запроса обновления TenantUser'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса обновления TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа на обновление TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]