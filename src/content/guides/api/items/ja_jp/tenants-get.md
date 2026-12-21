[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIは、あなたのテナントが管理しているテナントを返します。

ページネーションは `skip` クエリパラメーターで提供されます。テナントは `signUpDate` と `id` の順に、`100` 件ずつのページで返されます。

コストは返されたテナントの数に基づき、返されたテナント `10 件につき 1 クレジット` がかかります。

[inline-code-attrs-start title = 'Tenant cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

`Tenant` オブジェクトに `meta` パラメーターを定義し、一致するテナントを検索できます。例えば、キー `someKey` とメタ値 `some-value` の場合、このキー/値のペアを含むJSONオブジェクトを構築し、URIエンコードしてクエリパラメーターとしてフィルターに使用できます:

[inline-code-attrs-start title = 'メタによるテナント検索 cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'テナントリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** ページネーションのためにスキップするテナントの数。 **/
    skip?: number
    /** メタパラメーターでフィルターします。 **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'テナントレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]