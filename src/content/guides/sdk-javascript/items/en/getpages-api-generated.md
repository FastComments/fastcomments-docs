## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |

## Response

Returns: [`GetPagesAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPagesAPIResponse.ts)

## Example

[inline-code-attrs-start title = 'getPages Example'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: GetPagesAPIResponse = await getPages(tenantId);

const pages: APIPage[] = response.pages;

pages.forEach((page: APIPage) => {
  console.log(`Page URL: ${page.url}, Title: ${page.title}`);
});
[inline-code-end]
