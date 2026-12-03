## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Da |  |
| updateAPIPageData | UpdateAPIPageData | Da |  |

## Odgovor

Vrne: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Primer

[inline-code-attrs-start title = 'Primer patchPage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Posodobi metapodatke obstoječe strani za najemnika
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// Po želji preveri posodobljeno stran, ki jo vrne API
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Posodobljena stran "${updatedPage.title}" z ID-jem: ${updatedPage.id}`);
}
[inline-code-end]