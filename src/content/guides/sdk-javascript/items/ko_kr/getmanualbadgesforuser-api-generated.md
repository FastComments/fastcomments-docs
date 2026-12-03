## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| badgesUserId | string | 아니요 |  |
| commentId | string | 아니요 |  |
| sso | string | 아니요 |  |

## 응답

반환값: [`GetUserManualBadgesResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserManualBadgesResponse.ts)

## 예제

[inline-code-attrs-start title = 'getManualBadgesForUser 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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