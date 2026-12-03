## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| bulkCreateHashTagsBody | BulkCreateHashTagsBody | Não |  |

## Resposta

Retorna: [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/BulkCreateHashTagsResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de addHashTagsBulk'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "5a2c4104e4b0e4f8a9c1d2e3";

const bulkCreateHashTagsBody: BulkCreateHashTagsBody = {
  tags: [
    { name: "javascript", description: "JavaScript related comments" },
    { name: "announcements" }
  ]
};

const response: BulkCreateHashTagsResponse = await addHashTagsBulk(tenantId, bulkCreateHashTagsResponsePlaceholder);

const responseTyped: BulkCreateHashTagsResponse = response;

console.log(response.status);
[inline-code-end]