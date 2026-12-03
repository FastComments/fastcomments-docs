## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| page | number | Hayır |  |

## Yanıt

Döndürür: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Örnek

[inline-code-attrs-start title = 'getHashTags Örneği'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Opsiyonel page parametresi olmadan çağrı
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Opsiyonel page parametresi ile çağrı
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Yanıt verisine uygun türlerle erişim
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]