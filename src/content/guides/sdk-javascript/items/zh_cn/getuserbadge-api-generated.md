## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 响应

返回：[`APIGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeResponse.ts)

## 示例

[inline-code-attrs-start title = 'getUserBadge 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2d4e8f9b1c2d3e4f5a6b7c';
const badgeId: string = 'badge-top-commenter-2024';

const response: APIGetUserBadgeResponse = await getUserBadge(tenantId, badgeId);

const badge: APIUserBadge = response.badge;
console.log(`Badge: ${badge.name}, awarded on ${badge.awardedDate}`);
[inline-code-end]