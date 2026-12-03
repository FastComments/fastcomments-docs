## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| page | number | Ne |  |

## Odgovor

Vrne: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Primer

[inline-code-attrs-start title = 'Primer getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Klic brez neobveznega parametra page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Klic z neobveznim parametrom page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Dostop do podatkov odgovora s pravilnimi tipi
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]