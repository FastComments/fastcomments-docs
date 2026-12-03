## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| skip | number | Nein |  |

## Antwort

Gibt zurück: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'getEmailTemplates Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// E-Mail-Vorlagen für einen Tenant abrufen
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// Aufruf mit optionalem skip-Parameter für Paginierung
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// Aufruf ohne den optionalen skip-Parameter
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`Erste Seite abgerufen mit Status: ${firstPageStatus}`);
[inline-code-end]