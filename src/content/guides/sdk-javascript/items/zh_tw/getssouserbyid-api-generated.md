## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

回傳：[`GetSSOUserByIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUserByIdAPIResponse.ts)

## 範例

[inline-code-attrs-start title = 'getSSOUserById 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123456';
const ssoUserId: string = 'user_98765';

const response: GetSSOUserByIdAPIResponse = await getSSOUserById(tenantId, ssoUserId);

const user: APISSOUser | undefined = response.user;
if (user) {
  console.log(`SSO user email: ${user.email}`);
}
[inline-code-end]