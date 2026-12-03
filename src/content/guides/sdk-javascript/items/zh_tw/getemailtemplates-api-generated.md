## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| skip | number | 否 |  |

## 回應

回傳：[`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## 範例

[inline-code-attrs-start title = 'getEmailTemplates 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// 取得租戶的電子郵件範本
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// 呼叫時可選用 skip 參數進行分頁
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// 不使用可選的 skip 參數進行呼叫
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]