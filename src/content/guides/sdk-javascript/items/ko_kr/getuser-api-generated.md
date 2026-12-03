## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |

## 응답

반환값: [`GetUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetUserResponse.ts)

## 예제

[inline-code-attrs-start title = 'getUser 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const userId: string = 'user_789';

const response: GetUserResponse = await getUser(tenantId, userId);

const status: APIStatus = response.status;
const user: APIUser = response.user;

console.log(`상태 ${status}로 사용자 ${user.name}을(를) 가져왔습니다`);
[inline-code-end]