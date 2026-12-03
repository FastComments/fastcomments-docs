## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |

## 응답

반환값: [`GetPageByURLIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPageByURLIdAPIResponse.ts)

## 예제

[inline-code-attrs-start title = 'getPageByURLId 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async function main(): Promise<void> {
  const tenantId: string = '30dfca6740c1d9b7b3e29c94b7089c94';
  const urlId: string = 'my-blog-post-42';

  const response: GetPageByURLIdAPIResponse = await getPageByURLId(tenantId, urlId);

  const page: APIPage = response.page;
  console.log(`Page lookup: ${page.url} (${page.title})`);
}

main();
[inline-code-end]