## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| id | string | Yes |  |
| updateAPIPageData | UpdateAPIPageData | Yes |  |

## Response

Returns: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Example

[inline-code-attrs-start title = 'patchPage Example'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Update an existing page's metadata for a tenant
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// Optionally inspect the updated page returned by the API
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Updated page "${updatedPage.title}" with ID: ${updatedPage.id}`);
}
[inline-code-end]
