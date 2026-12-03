## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

回傳：[`APIGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressResponse.ts)

## 範例

[inline-code-attrs-start title = 'getUserBadgeProgressById 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a3a5f8a6c1a2b3c4d5e6f7a';

async function run(): Promise<void> {
  const response: APIGetUserBadgeProgressResponse = await getUserBadgeProgressById(tenantId, 'user-9f8e7d6c');

  const status: APIStatus = response.status;
  const progress: APIUserBadgeProgress = response.userBadgeProgress;

  console.log(`Badge progress retrieved with status ${status.code}: ${progress.badgeCount} badges earned`);
}

void run();
[inline-code-end]