## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |
| updateAPIPageData | UpdateAPIPageData | Ja |  |

## Antwort

Gibt zurück: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'patchPage Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Metadaten einer bestehenden Seite für einen Tenant aktualisieren
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// Optional die von der API zurückgegebene aktualisierte Seite inspizieren
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Updated page "${updatedPage.title}" with ID: ${updatedPage.id}`);
}
[inline-code-end]