[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 10; api-resource-header-end]

現在、アカウントに関連付けられたすべてのページ(または `/by-url-id` 経由で単一のページ)を取得することのみ可能です。より細かい検索をご希望の場合は、[お問い合わせください](https://fastcomments.com/auth/my-account/help)。

このエンドポイントは、ページネーションなしですべてのページを1つのレスポンスで返します。記事一覧に表示するなど、多数のページのコメント数が必要な場合は、代わりに[一括コメント数エンドポイント](/guide-comment-count-widgets.html#comment-count-apis)を使用してください。1回の呼び出しで最大2,000件の `urlId` 値のカウントを返し、APIクレジットを消費しません。

[inline-code-attrs-start title = 'Pages cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Pages リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pages レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### 役立つヒント

`Comment` API には `urlId` が必要です。利用可能な `urlId` 値がどのようなものかを確認するには、まず `Pages` API を呼び出してください。