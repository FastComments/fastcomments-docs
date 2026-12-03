## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |

## Réponse

Retourne : [`GetPagesAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetPagesAPIResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple getPages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: GetPagesAPIResponse = await getPages(tenantId);

const pages: APIPage[] = response.pages;

pages.forEach((page: APIPage) => {
  console.log(`Page URL: ${page.url}, Title: ${page.title}`);
});
[inline-code-end]