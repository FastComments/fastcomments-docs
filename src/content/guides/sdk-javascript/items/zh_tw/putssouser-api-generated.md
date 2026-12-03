## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |
| updateAPISSOUserData | UpdateAPISSOUserData | 是 |  |
| updateComments | boolean | 否 |  |

## 回應

回傳:[`PutSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PutSSOUserAPIResponse.ts)

## 範例

[inline-code-attrs-start title = 'putSSOUser 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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