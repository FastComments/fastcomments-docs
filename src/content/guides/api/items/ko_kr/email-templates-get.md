[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 API는 `page` 쿼리 파라미터로 제공되는 페이지네이션을 사용합니다. EmailTemplate은 `createdAt` 순으로, 그다음 `id` 순으로 정렬되어 `100`개씩 페이지 단위로 반환됩니다.

비용은 반환된 이메일 템플릿 수에 따라 결정되며, `10개당 1 크레딧`의 비용이 들고 최소 `1` 크레딧입니다.

[inline-code-attrs-start title = 'EmailTemplate cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 가져올 페이지, 0부터 시작. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됨. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 실패 시 포함됨. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]