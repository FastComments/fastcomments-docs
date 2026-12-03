## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| skip | number | Ne |  |

## Odgovor

Vraća: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## Primjer

[inline-code-attrs-start title = 'Primjer za getEmailTemplates'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Dohvaća predloške e-pošte za najmoprimca
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// Poziv s neobaveznim parametrom skip za paginaciju
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// Poziv bez neobaveznog parametra skip
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`Prva stranica dohvaćena sa statusom: ${firstPageStatus}`);
[inline-code-end]