[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは、IDを指定して単一のSSOユーザーを削除します。

このユーザー向けのペイロードを指定してコメントウィジェットを再度読み込むと、ユーザーはシームレスに再作成されることに注意してください。

`deleteComments` クエリパラメータを使用すると、ユーザーのコメントを削除できます。これを true に設定した場合、以下の点に注意してください:

1. ユーザーのすべてのコメントがリアルタイムで削除されます。
2. すべての __子__ (孤立した) コメントは、各コメントに関連付けられたページの設定に基づいて、削除または匿名化されます。例えば、スレッド削除モードが「anonymize」の場合、返信は残り、ユーザーのコメントは匿名化されます。これは `commentDeleteMode` が `Remove` (デフォルト値) の場合にのみ適用されます。
3. `creditsCost` は `2` になります。

### 匿名化されたコメント

`commentDeleteMode=1` を設定することで、ユーザーのコメントを保持したまま匿名化することができます。

ユーザーのコメントが匿名化された場合、以下の値が null に設定されます:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` と `isDeletedUser` は `true` に設定されます。

レンダリング時、コメントウィジェットはユーザー名に `DELETED_USER_PLACEHOLDER` (デフォルト: "[deleted]") を、コメントに `DELETED_CONTENT_PLACEHOLDER` を使用します。これらはウィジェットカスタマイズUIからカスタマイズできます。

### 例

[inline-code-attrs-start title = 'SSOUser 削除の cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 削除リクエストの構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 削除レスポンスの構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]