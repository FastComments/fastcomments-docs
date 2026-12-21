[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIは、`skip` クエリパラメータによるページネーションを使用します。TenantUserは `100` 件ずつページ単位で、`signUpDate`、`username`、`id` の順にソートされて返されます。

コストは返されたテナントユーザーの数に基づき、返されたテナントユーザー `10 件ごとに 1 クレジット` がかかります。

[inline-code-attrs-start title = 'TenantUser cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** ページネーションのためにスキップするテナントユーザーの数。 **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]