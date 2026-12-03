## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| page | number | No |  |

## Risposta

Restituisce: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Chiamata senza il parametro opzionale page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Chiamata con il parametro opzionale page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Accesso ai dati della risposta con i tipi corretti
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]