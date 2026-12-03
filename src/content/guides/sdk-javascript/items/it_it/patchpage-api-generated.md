## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| id | string | Sì |  |
| updateAPIPageData | UpdateAPIPageData | Sì |  |

## Risposta

Restituisce: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di patchPage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Aggiorna i metadati di una pagina esistente per un tenant
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// Facoltativamente, ispeziona la pagina aggiornata restituita dall'API
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Pagina "${updatedPage.title}" aggiornata con ID: ${updatedPage.id}`);
}
[inline-code-end]