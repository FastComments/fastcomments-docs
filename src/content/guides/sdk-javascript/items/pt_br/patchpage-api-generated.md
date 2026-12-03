## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| id | string | Sim |  |
| updateAPIPageData | UpdateAPIPageData | Sim |  |

## Resposta

Retorna: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de patchPage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Atualiza os metadados de uma página existente para um tenant
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// Opcionalmente, inspeciona a página atualizada retornada pela API
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Página "${updatedPage.title}" atualizada com ID: ${updatedPage.id}`);
}
[inline-code-end]