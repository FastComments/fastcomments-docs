## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

回傳：[`GetEmailTemplateResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplateResponse.ts)

## 範例

[inline-code-attrs-start title = 'getEmailTemplate 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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