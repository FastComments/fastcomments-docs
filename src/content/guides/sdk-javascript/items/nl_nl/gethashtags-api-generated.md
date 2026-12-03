## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| page | number | Nee |  |

## Response

Geeft terug: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'getHashTags Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Aanroepen zonder optionele page parameter
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Aanroepen met optionele page parameter
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Toegang tot responsedata met correcte types
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]