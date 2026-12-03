## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| userId | string | No |  |
| limit | number | No |  |
| skip | number | No |  |

## תגובה

מחזיר: [`APIGetUserBadgeProgressListResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressListResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getUserBadgeProgressList'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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