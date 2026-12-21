[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIは、`skip` クエリパラメータによるページネーションを使用します。モデレーターは `100` 件ずつのページで返され、`createdAt` と `id` の順に並べられます。

コストは返されたモデレーターの数に基づき、`10` 件のモデレーターごとに `1 クレジット` かかります。

[inline-code-attrs-start title = 'モデレーター cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'モデレーターリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** ページネーションのためにスキップするモデレーターの数。 **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'モデレーターレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]