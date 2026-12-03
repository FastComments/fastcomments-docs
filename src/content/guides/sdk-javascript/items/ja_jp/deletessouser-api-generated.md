## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| id | string | はい |  |
| deleteComments | boolean | いいえ |  |
| commentDeleteMode | string | いいえ |  |

## レスポンス

戻り値: [`DeleteSSOUserAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/DeleteSSOUserAPIResponse.ts)

## 例

[inline-code-attrs-start title = 'deleteSSOUser の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5620fd5bcb298994246e45f9';
const ssoUserId: string = 'user-8842';

// コメントを削除せずにSSOユーザーを削除する
const response: DeleteSSOUserAPIResponse = await deleteSSOUser(tenantId, ssoUserId);

// コメントも一緒にSSOユーザーを削除する
const deleteComments: boolean = true;
const commentDeleteMode: string = 'hard-delete';
const fullResponse: DeleteSSOUserAPIResponse = await deleteSSOUser(
  tenantId,
  ssoUserId,
  deleteComments,
  commentDeleteMode
);
[inline-code-end]