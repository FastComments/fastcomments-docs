## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| id | string | Evet |  |
| updateAPISSOUserData | UpdateAPISSOUserData | Evet |  |
| updateComments | boolean | Hayır |  |

## Yanıt

Döndürür: [`PutSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PutSSOUserAPIResponse.ts)

## Örnek

[inline-code-attrs-start title = 'putSSOUser Örneği'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "demo-demo-tenant";

const ssoUserData: UpdateAPISSOUserData = {
  email: "jane.doe@acme.com",
  username: "jane.doe",
  avatar: "https://acme.com/avatars/jane-doe.png",
  isAdmin: false
};

const result: PutSSOUserAPIResponse = await putSSOUser(
  tenantId,
  "user-8842f100",
  ssoUserData,
  true
);
[inline-code-end]