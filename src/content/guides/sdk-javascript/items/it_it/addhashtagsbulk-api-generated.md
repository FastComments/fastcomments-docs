## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| bulkCreateHashTagsBody | BulkCreateHashTagsBody | No |  |

## Risposta

Restituisce: [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/BulkCreateHashTagsResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di addHashTagsBulk'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "5a2c4104e4b0e4f8a9c1d2e3";

const bulkCreateHashTagsBody: BulkCreateHashTagsBody = {
  tags: [
    { name: "javascript", description: "Commenti relativi a JavaScript" },
    { name: "announcements" }
  ]
};

const response: BulkCreateHashTagsResponse = await addHashTagsBulk(tenantId, bulkCreateHashTagsResponsePlaceholder);

const responseTyped: BulkCreateHashTagsResponse = response;

console.log(response.status);
[inline-code-end]