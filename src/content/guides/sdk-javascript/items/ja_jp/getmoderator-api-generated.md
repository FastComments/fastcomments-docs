## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| id | string | はい |  |

## レスポンス

戻り値: [`GetModeratorResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetModeratorResponse.ts)

## 例

[inline-code-attrs-start title = 'getModerator の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a1e0f1e2b34e300014a6d32';
const moderatorId: string = 'mod_8f4b9c2d1a7e';

const response: GetModeratorResponse = await getModerator(tenantId, moderatorId);

const status: APIStatus = response.status;
const moderator: APIModerator = response.moderator;

console.log(`Moderator ${moderator.name} loaded with status: ${status}`);
[inline-code-end]