## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| bulkCreateHashTagsBody | BulkCreateHashTagsBody | Nej |  |

## Svar

Returnerer: [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/BulkCreateHashTagsResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'addHashTagsBulk Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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