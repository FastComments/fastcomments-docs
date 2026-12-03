## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Da |  |
| deleteComments | boolean | Ne |  |
| commentDeleteMode | string | Ne |  |

## Odgovor

Vrne: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## Primer

[inline-code-attrs-start title = 'Primer deleteSSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// Izbriši SSO uporabnika brez brisanja njegovih komentarjev
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// Izbriši SSO uporabnika skupaj z njegovimi komentarji
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]