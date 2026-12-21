[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API koristi paginaciju, koju obezbeđuje `page` query parametar. EmailTemplates se vraćaju u stranicama od `100`, sortirane po `createdAt`, a zatim po `id`.

Cena se zasniva na broju vraćenih email šablona, i iznosi `1 kredit na 10` vraćenih email šablona, sa minimumom od `1`.

[inline-code-attrs-start title = 'EmailTemplate cURL primer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate struktura zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Stranica koju treba preuzeti, počevši od 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'EmailTemplate struktura odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno u slučaju neuspeha. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]