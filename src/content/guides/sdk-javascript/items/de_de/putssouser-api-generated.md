## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |
| updateAPISSOUserData | UpdateAPISSOUserData | Ja |  |
| updateComments | boolean | Nein |  |

## Antwort

Gibt zurück: [`PutSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PutSSOUserAPIResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'putSSOUser Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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