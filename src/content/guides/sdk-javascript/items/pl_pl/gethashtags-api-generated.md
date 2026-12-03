## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| page | number | Nie |  |

## Odpowiedź

Zwraca: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Przykład

[inline-code-attrs-start title = 'Przykład getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Wywołanie bez opcjonalnego parametru page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Wywołanie z opcjonalnym parametrem page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Dostęp do danych odpowiedzi z odpowiednimi typami
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]