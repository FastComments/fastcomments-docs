## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| skip | number | Ne |  |

## Odgovor

Vraća: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## Primer

[inline-code-attrs-start title = 'getEmailTemplates Primer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Dohvatanje email šablona za tenant
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// Poziv sa opcionim skip parametrom za paginaciju
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// Poziv bez opcionog skip parametra
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`Prva stranica dohvaćena sa statusom: ${firstPageStatus}`);
[inline-code-end]