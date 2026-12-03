## Παράμετροι

| Όνομα | Τύπος | Απαραίτητο | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| page | number | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Κλήση χωρίς την προαιρετική παράμετρο page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Κλήση με την προαιρετική παράμετρο page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Πρόσβαση στα δεδομένα της απάντησης με σωστούς τύπους
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]