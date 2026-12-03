## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| id | string | Sim |  |
| updateAPISSOUserData | UpdateAPISSOUserData | Sim |  |
| updateComments | boolean | Não |  |

## Resposta

Retorna: [`PatchSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchSSOUserAPIResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de patchSSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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