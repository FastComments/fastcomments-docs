## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |
| deleteComments | boolean | 否 |  |
| commentDeleteMode | string | 否 |  |

## 回應

回傳:[`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## 範例

[inline-code-attrs-start title = 'deleteSSOUser 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// 刪除 SSO 使用者但不刪除其留言
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// 刪除 SSO 使用者及其留言
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]