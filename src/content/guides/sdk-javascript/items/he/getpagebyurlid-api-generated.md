## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| urlId | string | כן |  |

## תגובה

מחזיר: [`GetPageByURLIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPageByURLIdAPIResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getPageByURLId'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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