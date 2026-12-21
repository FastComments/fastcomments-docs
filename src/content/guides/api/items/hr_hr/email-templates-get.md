[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API koristi paginaciju, koju omogućuje `page` query parametar. EmailTemplates se vraćaju u stranicama od `100`, sortirano po `createdAt`, a zatim po `id`.

Trošak se temelji na broju vraćenih email predložaka, i iznosi `1 kredit na 10` vraćenih email predložaka, s minimumom od `1`.

[inline-code-attrs-start title = 'EmailTemplate cURL primjer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura EmailTemplate zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Stranica koju treba dohvatiti, počevši od 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura EmailTemplate odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspjeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno u slučaju neuspjeha. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]