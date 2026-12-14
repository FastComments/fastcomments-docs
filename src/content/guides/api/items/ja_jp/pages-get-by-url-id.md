[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

個々のページは、対応する `urlId` によって取得できます。これは、ページのタイトルやコメント数を調べる際に便利です。

一度に多数のページのコメント数を取得するには、[一括コメント数エンドポイント](/guide-comment-count-widgets.html#comment-count-apis) を使用してください。このエンドポイントでは、1回の呼び出しで最大2,000件の `urlId` 値を指定できます。

[inline-code-attrs-start title = 'URL IDによるページ取得のcURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'URL IDによるページ取得リクエストの構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'URL IDによるページ取得レスポンスの構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### 役立つヒント

`urlId` などの値はURIエンコードすることを忘れないでください。