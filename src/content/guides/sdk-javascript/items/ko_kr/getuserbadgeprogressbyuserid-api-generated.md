## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| userId | string | 예 |  |

## 응답

반환값: [`APIGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIGetUserBadgeProgressResponse.ts)

## 예제

[inline-code-attrs-start title = 'getUserBadgeProgressByUserId 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a34c8d4f7a4c92f3c4b1234';
const userId: string = 'user_8f3d21a9bc47';

const response: APIGetUserBadgeProgressResponse = await getUserBadgeProgressByUserId(tenantId, userId);

const status: APIStatus = response.status;
const progress: APIUserBadgeProgress = response.badgeProgress;

console.log(`사용자 ${userId}의 배지 진행 상황: ${progress.badgesEarned}개 획득`);
console.log(`요청 상태: ${status.success}`);
[inline-code-end]