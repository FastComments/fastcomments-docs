## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| skip | number | Hayır |  |

## Yanıt

Döndürür: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## Örnek

[inline-code-attrs-start title = 'getEmailTemplates Örneği'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Bir kiracı için e-posta şablonlarını getir
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// Sayfalama için isteğe bağlı skip parametresiyle çağır
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// İsteğe bağlı skip parametresi olmadan çağır
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]