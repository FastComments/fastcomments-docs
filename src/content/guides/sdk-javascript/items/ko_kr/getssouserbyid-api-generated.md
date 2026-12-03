## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |

## 응답

반환값: [`GetSSOUserByIdAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUserByIdAPIResponse.ts)

## 예제

[inline-code-attrs-start title = 'getSSOUserById 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123456';
const ssoUserId: string = 'user_98765';

const response: GetSSOUserByIdAPIResponse = await getSSOUserById(tenantId, ssoUserId);

const user: APISSOUser | undefined = response.user;
if (user) {
  console.log(`SSO user email: ${user.email}`);
}
[inline-code-end]