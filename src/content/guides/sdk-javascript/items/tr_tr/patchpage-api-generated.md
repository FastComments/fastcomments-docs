## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| id | string | Evet |  |
| updateAPIPageData | UpdateAPIPageData | Evet |  |

## Yanıt

Döndürür: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Örnek

[inline-code-attrs-start title = 'patchPage Örneği'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Bir kiracı için mevcut sayfanın meta verilerini güncelle
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// İsteğe bağlı olarak API tarafından döndürülen güncellenmiş sayfayı incele
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`"${updatedPage.title}" sayfası güncellendi, ID: ${updatedPage.id}`);
}
[inline-code-end]