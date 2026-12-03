## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |
| deleteComments | boolean | 아니요 |  |
| commentDeleteMode | string | 아니요 |  |

## 응답

반환값: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## 예제

[inline-code-attrs-start title = 'deleteSSOUser 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// 댓글을 삭제하지 않고 SSO 사용자 삭제
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// SSO 사용자와 해당 사용자의 댓글을 함께 삭제
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]