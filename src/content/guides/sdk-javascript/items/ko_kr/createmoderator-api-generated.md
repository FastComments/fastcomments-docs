## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createModeratorBody | CreateModeratorBody | 예 |  |

## 응답

반환값: [`CreateModeratorResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateModeratorResponse.ts)

## 예제

[inline-code-attrs-start title = 'createModerator 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'headless_5f2a9c8e1b3d4a7f9e0c';

const createModeratorBody: CreateModeratorBody = {
  email: 'sarah.chen@fastcomments.com',
  name: 'Sarah Chen',
  permissions: ['moderate-comments', 'ban-users'],
  notifyOnNewComments: true
};

const response: CreateModeratorResponse = await createModerator(tenantId, createModeratorBody);

const status: APIStatus = response.status;
const moderator: APIModerator | undefined = response.moderator;
console.log(`상태: ${status}로 모더레이터가 생성되었습니다`);
[inline-code-end]