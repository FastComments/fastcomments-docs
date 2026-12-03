## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |
| deleteComments | boolean | Nee |  |
| commentDeleteMode | string | Nee |  |

## Response

Geeft terug: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'deleteSSOUser Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// Verwijder een SSO-gebruiker zonder hun reacties te verwijderen
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// Verwijder een SSO-gebruiker samen met hun reacties
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]