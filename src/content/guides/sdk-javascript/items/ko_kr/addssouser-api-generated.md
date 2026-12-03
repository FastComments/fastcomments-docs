## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createAPISSOUserData | CreateAPISSOUserData | 예 |  |

## 응답

반환값: [`AddSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/AddSSOUserAPIResponse.ts)

## 예제

[inline-code-attrs-start title = 'addSSOUser 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a3a4b6c8f9d1e2f3a4b5c6d';

const ssoUserData: CreateAPISSOUserData = {
  id: 'user-12345',
  username: 'jane_doe',
  email: 'jane.doe@acmecorp.com',
  avatar: 'https://acmecorp.com/avatars/jane-doe.png',
  isAdmin: false
};

const response: AddSSOUserAPIResponse = await addSSOUser(tenantId, ssoUserData);

const createdUser: APISSOUser | undefined = response.user;
console.log(`SSO user created: ${createdUser?.id ?? 'unknown'}`);
[inline-code-end]