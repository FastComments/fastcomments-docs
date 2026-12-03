## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |
| updateAPISSOUserData | UpdateAPISSOUserData | Ja |  |
| updateComments | boolean | Nee |  |

## Response

Geeft terug: [`PatchSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchSSOUserAPIResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'patchSSOUser Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const ssoUserId: string = 'user-8842';
const updateData: UpdateAPISSOUserData = {
  username: 'jane.doe92',
  email: 'jane.doe@acmecorp.com',
  avatar: 'https://cdn.acmecorp.com/avatars/janedoe.png',
  isAdmin: false
};

const response: PatchSSOUserAPIResponse = await patchSSOUser(tenantId, ssoUserId, updateData, true);

const updatedUser: APISSOUser = response.user;
console.log(`Updated SSO user: ${updatedUser.username}`);
[inline-code-end]