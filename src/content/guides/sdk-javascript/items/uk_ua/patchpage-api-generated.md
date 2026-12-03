## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| id | string | Так |  |
| updateAPIPageData | UpdateAPIPageData | Так |  |

## Відповідь

Повертає: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад patchPage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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