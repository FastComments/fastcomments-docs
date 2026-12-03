## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createHashTagBody | CreateHashTagBody | Ne |  |

## Odgovor

Vraća: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## Primjer

[inline-code-attrs-start title = 'addHashTag primjer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Create a hashtag for a tenant
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// Check the resulting status
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// Optional: call without the create body to use defaults
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]