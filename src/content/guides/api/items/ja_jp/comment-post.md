[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIエンドポイントは、コメントを作成する機能を提供します。

一般的なユースケースは、カスタムUI、統合、またはインポートです。

注意点:

- このAPIは、必要に応じてコメントウィジェットを「ライブ」で更新できます(この場合、`creditsCost` が `1` から `2` に増加します)。
- メールアドレスが提供された場合、このAPIは自動的にシステム内にユーザーオブジェクトを作成します。
- 異なるメールアドレスで同じユーザー名のコメントを2つ保存しようとすると、2つ目のコメントでエラーが発生します。
- `parentId` を指定し、子コメントの `notificationSentForParent` が false の場合、**親コメントの通知を送信します**。これは1時間ごとに行われます(送信されるメールの数を減らすため、通知をまとめてバッチ処理します)。
- ユーザー作成時にウェルカムメールやコメント確認メールを送信したい場合は、クエリパラメータの `sendEmails` を `true` に設定してください。
- このAPI経由で作成されたコメントは、管理アプリのアナリティクスページおよびモデレーションページに表示されます。
- 設定が有効になっている場合、「不適切な言葉」はコメント投稿者名やコメントテキスト内で引き続きマスクされます。
- このAPI経由で作成されたコメントも、必要に応じてスパムチェックの対象にできます。
- カスタマイズルール管理ページで設定された最大コメント長などの設定は、ここでも適用されます。

コメントウィジェットに表示されるために必要な最小限のデータは以下の通りです:

[inline-code-attrs-start title = '最小限のコメントPOST cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

より現実的なリクエストは以下のようになります:

[inline-code-attrs-start title = 'コメントPOST cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = 'コメントPOSTリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** 同じurlIdを持つコメントウィジェットのインスタンスを閲覧しているユーザーに対して、コメントを「ライブ」で表示するかどうか。注意: クレジットコストが1から2に倍増します。 **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'コメントPOSTレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** 失敗時に含まれます。 **/
    reason?: string
    /** 作成されたコメント。 **/
    comment?: Comment
    /** 関連するユーザー。既に存在していた場合とそうでない場合があります。 **/
    user?: User
}
[inline-code-end]