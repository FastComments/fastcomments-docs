## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |
| deleteComments | boolean | Nej |  |
| commentDeleteMode | string | Nej |  |

## Svar

Returnerer: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'deleteSSOUser Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// Slet en SSO-bruger uden at slette deres kommentarer
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// Slet en SSO-bruger sammen med deres kommentarer
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]