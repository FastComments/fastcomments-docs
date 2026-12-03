## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| id | string | Tak |  |
| deleteComments | boolean | Nie |  |
| commentDeleteMode | string | Nie |  |

## Odpowiedź

Zwraca: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## Przykład

[inline-code-attrs-start title = 'Przykład deleteSSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// Usunięcie użytkownika SSO bez usuwania jego komentarzy
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// Usunięcie użytkownika SSO wraz z jego komentarzami
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]