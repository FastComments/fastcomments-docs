[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIエンドポイントは、単一のコメントを更新する機能を提供します。

注意点:

- このAPIは、必要に応じてコメントウィジェットを「ライブ」で更新できます(これにより基本の `creditsCost` が `1` から `2` に増加します)。
  - これにより、ページ間でコメントを「ライブ」で移行できます(`urlId` の変更)。
  - 移行には追加で `2` クレジットがかかります。ページは事前計算されており、CPU負荷が高いためです。
- 作成APIとは異なり、このAPIはメールアドレスが提供された場合でも、ユーザーオブジェクトを自動的に作成しません。
- このAPI経由で更新されたコメントも、必要に応じてスパムチェックの対象となります。
- カスタマイズルール管理ページで設定された最大コメント長などの設定は、ここでも適用されます。
- ユーザーが自分のコメントテキストを更新できるようにするには、リクエストボディに `comment` を指定するだけです。結果の `commentHTML` は自動的に生成されます。
  - `comment` と `commentHTML` の両方を指定した場合、HTMLは自動生成されません。
  - ユーザーが新しいテキストにメンションやハッシュタグを追加した場合でも、`POST` APIと同様に処理されます。
- コメントの `commenterEmail` を更新する場合は、`userId` も指定することをお勧めします。指定しない場合、そのメールアドレスを持つユーザーがテナントに属していることを確認する必要があります。確認できないとリクエストは失敗します。
- 対象のコメントがロックされている場合(`isLocked: true`)、リクエストは `code: 'locked'` で拒否されます。まずコメントのロックを解除し、更新してから、必要に応じて再度ロックしてください。


[inline-code-attrs-start title = '最小限のコメントPATCH cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'コメントPATCHリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** 更新を行うユーザー。必要に応じて、そのユーザーがコメントを編集できるかどうかの確認に使用できます。 **/
    contextUserId?: string
	/** 新しいコメントがスパムに見えないかチェックするかどうか? **/
    doSpamCheck?: 'true' | 'false'
	/** 同じurlIdを持つコメントウィジェットを表示しているユーザーに対して、コメントを「ライブ」で表示するかどうか。注意: クレジットコストが1から2に倍増します。 **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'コメントPATCHレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** 失敗時に含まれます。 **/
    reason?: string
}
[inline-code-end]