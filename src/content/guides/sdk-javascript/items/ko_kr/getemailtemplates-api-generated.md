## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| skip | number | 아니요 |  |

## 응답

반환값: [`GetEmailTemplatesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetEmailTemplatesResponse.ts)

## 예제

[inline-code-attrs-start title = 'getEmailTemplates 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// 테넌트의 이메일 템플릿을 가져옵니다
const tenantId: string = '5a2b6c3f8f9d1e2a3b4c5d6e';

// 페이지네이션을 위한 선택적 skip 매개변수와 함께 호출합니다
const response: GetEmailTemplatesResponse = await getEmailTemplates(tenantId, 0);
const templates: APICustomEmailTemplate[] = response.templates;
console.log(`Status: ${response.status}, Templates: ${templates.length}`);

// 선택적 skip 매개변수 없이 호출합니다
const firstPage: GetEmailTemplatesResponse = await getEmailTemplates(tenantId);
const firstPageStatus: APIStatus = firstPage.status;
console.log(`First page fetched with status: ${firstPageStatus}`);
[inline-code-end]