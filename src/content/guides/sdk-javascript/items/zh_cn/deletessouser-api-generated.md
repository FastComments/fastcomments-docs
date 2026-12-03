## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |
| deleteComments | boolean | 否 |  |
| commentDeleteMode | string | 否 |  |

## 响应

返回：[`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## 示例

[inline-code-attrs-start title = 'deleteSSOUser 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// 删除一个 SSO 用户，但不删除其评论
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// 删除一个 SSO 用户，同时删除其评论
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]