[api-resource-header-start name = 'TenantUser'; route = 'PUT /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは、単一の `TenantUser` を置き換える機能を提供します。

`TenantUser` の置き換えには、以下の制限があります:

- `signUpDate` は未来の日付にできません。
- `locale` は[サポートされているロケール](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1)のリストに含まれている必要があります。
- `username` は FastComments.com 全体で一意である必要があります。これが問題になる場合は、代わりに SSO の使用をお勧めします。
- `email` は FastComments.com 全体で一意である必要があります。これが問題になる場合は、代わりに SSO の使用をお勧めします。
- ユーザーの `tenantId` は更新できません。

`TenantUser` は以下のように作成できます。

[inline-code-attrs-start title = 'TenantUser 置き換え cURL 例'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PUT \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 置き換えリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser 置き換えレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]