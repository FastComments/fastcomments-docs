## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| skip | number | Non |  |

## Réponse

Retourne : [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple de getEmailTemplates'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Récupérer les modèles d'e-mails pour un tenant
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// Appel avec le paramètre optionnel skip pour la pagination
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// Appel sans le paramètre optionnel skip
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]