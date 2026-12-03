## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| id | string | Sí |  |
| updateAPIPageData | UpdateAPIPageData | Sí |  |

## Respuesta

Devuelve: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de patchPage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Actualizar los metadatos de una página existente para un tenant
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// Opcionalmente inspeccionar la página actualizada devuelta por la API
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Updated page "${updatedPage.title}" with ID: ${updatedPage.id}`);
}
[inline-code-end]