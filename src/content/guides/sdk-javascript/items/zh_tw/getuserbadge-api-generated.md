## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

回傳：[`APIGetUserBadgeResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeResponse.ts)

## 範例

[inline-code-attrs-start title = 'getUserBadge 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2d4e8f9b1c2d3e4f5a6b7c';
const badgeId: string = 'badge-top-commenter-2024';

const response: APIGetUserBadgeResponse = await getUserBadge(tenantId, badgeId);

const badge: APIUserBadge = response.badge;
console.log(`Badge: ${badge.name}, awarded on ${badge.awardedDate}`);
[inline-code-end]