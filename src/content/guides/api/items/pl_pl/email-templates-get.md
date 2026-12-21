[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

To API korzysta ze stronicowania, udostępnianego za pomocą parametru zapytania `page`. EmailTemplates są zwracane w stronach po `100`, posortowane według `createdAt`, a następnie `id`.

Koszt zależy od liczby zwróconych szablonów e-mail i wynosi `1 kredyt za 10` zwróconych szablonów e-mail, z minimum `1`.

[inline-code-attrs-start title = 'Przykład cURL dla EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Strona do pobrania, zaczynając od 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]