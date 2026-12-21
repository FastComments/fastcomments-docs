[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIは、`page` クエリパラメータによるページネーションを使用します。EmailTemplateは `createdAt`、続いて `id` の順にソートされ、`100` 件ずつのページで返されます。

コストは返されたメールテンプレートの数に基づき、`10件あたり1クレジット`、最低 `1` クレジットです。

[inline-code-attrs-start title = 'EmailTemplate cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 取得するページ番号、0から開始。 **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]