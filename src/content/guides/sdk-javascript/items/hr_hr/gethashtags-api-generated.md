## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| page | number | Ne |  |

## Odgovor

Vraća: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Primjer

[inline-code-attrs-start title = 'getHashTags primjer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Poziv bez opcionalnog parametra page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Poziv s opcionalnim parametrom page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Pristup podacima odgovora s odgovarajućim tipovima
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]