## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| skip | number | No |  |

## Respuesta

Devuelve: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getEmailTemplates'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Obtener las plantillas de correo electrónico de un tenant
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// Llamar con el parámetro opcional skip para paginación
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// Llamar sin el parámetro opcional skip
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]