## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createHashTagBody | CreateHashTagBody | Ne |  |

## Odgovor

Vraća: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## Primer

[inline-code-attrs-start title = 'addHashTag Primer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Kreiranje heštaga za zakupca (tenant)
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// Provera rezultujućeg statusa
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// Opciono: poziv bez tela za kreiranje radi korišćenja podrazumevanih vrednosti
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]