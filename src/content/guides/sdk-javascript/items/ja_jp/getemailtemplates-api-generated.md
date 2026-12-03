## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| skip | number | いいえ |  |

## レスポンス

戻り値: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## 例

[inline-code-attrs-start title = 'getEmailTemplates の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// テナントのメールテンプレートを取得する
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// ページネーション用のオプションの skip パラメータを指定して呼び出す
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// オプションの skip パラメータを指定せずに呼び出す
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]