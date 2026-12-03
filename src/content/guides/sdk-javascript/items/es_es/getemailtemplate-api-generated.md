## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| id | string | Sí |  |

## Respuesta

Devuelve: [`GetEmailTemplateResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplateResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getEmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '53fb4a4cf9a41f2e1f6a9d8c';
const templateId: string = 'custom-welcome-email';

const response: GetEmailTemplateResponse = await getEmailTemplate(tenantId, templateId);

if (response.status === 'success') {
  const template: APICustomEmailTemplate = response.emailTemplate;
  console.log(`Template: ${template.name}`);
  console.log(`Subject: ${template.subjectLine}`);
  console.log(`Body:\n${template.body}`);
} else {
  console.log(`Failed to fetch email template: ${response.reason}`);
}
[inline-code-end]