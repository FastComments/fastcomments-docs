[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは、単一の `TenantUser` を更新する機能を提供します。

`TenantUser` の更新には、以下の制限があります:

- `signUpDate` は未来の日付にできません。
- `locale` は[サポートされているロケール](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1)のリストに含まれている必要があります。
- `username` は FastComments.com 全体で一意である必要があります。これが問題になる場合は、代わりに SSO の使用をお勧めします。
- `email` は FastComments.com 全体で一意である必要があります。これが問題になる場合は、代わりに SSO の使用をお勧めします。
- ユーザーの `tenantId` は更新できません。

`TenantUser` は以下のように更新できます。

[inline-code-attrs-start title = 'TenantUser 更新 cURL 例'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 更新リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 更新レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]