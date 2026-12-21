[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは最大1000件の `QuestionResults` オブジェクトをページネーション付きで一度に返します。コストは100オブジェクトごとに1クレジットです。結果は `createdAt` の昇順でソートされます。さまざまなパラメータでフィルタリングできます。

[inline-code-attrs-start title = 'QuestionResults の例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** ページネーション用。0から開始。 **/
    skip?: number
    /** ページネーション用。 **/
    limit?: number
    /** 特定のページの結果を取得。 **/
    urlId?: string
    /** 特定のユーザーの結果を取得。 **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]