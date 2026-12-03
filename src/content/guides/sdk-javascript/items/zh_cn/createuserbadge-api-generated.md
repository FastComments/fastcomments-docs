## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createUserBadgeParams | CreateUserBadgeParams | 是 |  |

## 响应

返回：[`APICreateUserBadgeResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APICreateUserBadgeResponse.ts)

## 示例

[inline-code-attrs-start title = 'createUserBadge 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const createUserBadgeParams: CreateUserBadgeParams = {
  userId: 'user_789xyz',
  badgeId: 'top_commenter_2024',
  awardedAt: '2024-06-15T14:30:00Z',
  notificationMessage: 'You earned the Top Commenter badge for 2024!'
};

const response: APICreateUserBadgeResponse = await createUserBadge(tenantId, createUserBadgeParams);

const badge: APIUserBadge = response.userBadge;
const requestSucceeded: boolean = response.status === 'success';

if (requestSucceeded) {
  console.log(`Badge created: ${badge.badgeId} for user ${badge.userId}`);
}
[inline-code-end]