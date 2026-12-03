## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| badgesUserId | string | 否 |  |
| commentId | string | 否 |  |
| sso | string | 否 |  |

## 响应

返回：[`GetUserManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserManualBadgesResponse.ts)

## 示例

[inline-code-attrs-start title = 'getManualBadgesForUser 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1b2c3d4e5f6g7h8i9j';

const response: GetUserManualBadgesResponse = await getManualBadgesForUser({
  tenantId,
  badgesUserId: 'user-abc-123'
});

console.log(response.status, response.badges);

const commentScoped: GetUserManualBadgesResponse = await getManualBadgesForUser({
  tenantId,
  commentId: 'comment-xyz-789',
  sso: 'ey.abc.example-sso-token'
});

console.log(commentScoped.status);
[inline-code-end]