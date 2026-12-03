## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| userId | string | 否 |  |
| limit | number | 否 |  |
| skip | number | 否 |  |

## 响应

返回：[`APIGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressListResponse.ts)

## 示例

[inline-code-attrs-start title = 'getUserBadgeProgressList 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const response: APIGetUserBadgeProgressListResponse = await getUserBadgeProgressList(
  tenantId,
  {
    limit: 25,
    skip: 0
  }
);

const status: APIStatus = response.status;
const badgeProgress: APIUserBadgeProgress[] = response.badgeProgress ?? [];

console.log(`Fetched ${badgeProgress.length} badge progress entries with status: ${status.success}`);
[inline-code-end]