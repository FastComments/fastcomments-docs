## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Da |  |
| deleteComments | boolean | Ne |  |
| commentDeleteMode | string | Ne |  |

## Odgovor

Vraća: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## Primjer

[inline-code-attrs-start title = 'Primjer za deleteSSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// Brisanje SSO korisnika bez brisanja njegovih komentara
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// Brisanje SSO korisnika zajedno s njegovim komentarima
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]