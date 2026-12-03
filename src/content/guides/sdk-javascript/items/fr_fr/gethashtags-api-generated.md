## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| page | number | Non |  |

## Réponse

Retourne : [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Appel sans le paramètre optionnel page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Appel avec le paramètre optionnel page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Accès aux données de la réponse avec les types appropriés
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]