[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

現在、お使いのアカウントに関連付けられたすべてのページ(または `/by-url-id` 経由で単一のページ)を取得することのみ可能です。より細かい検索が必要な場合は、[お問い合わせください](https://fastcomments.com/auth/my-account/help)。

コストは返されるページ数に基づいており、返されるページ `1,000 件あたり 1 クレジット`、最低 `1` クレジットです。

このエンドポイントはページネーションなしですべてのページを 1 回のレスポンスで返します。記事リストに表示するなど、多くのページのコメント数が必要な場合は、代わりに[一括コメント数エンドポイント](/guide-comment-count-widgets.html#comment-count-apis)を使用してください。1 回の呼び出しで最大 2,000 件の `urlId` 値のカウントを返し、API クレジットを消費しません。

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
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### 役立つヒント

`Comment` API には `urlId` が必要です。利用可能な `urlId` 値がどのようなものかを確認するには、まず `Pages` API を呼び出してください。