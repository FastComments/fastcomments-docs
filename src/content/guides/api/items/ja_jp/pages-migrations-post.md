[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは、コメントとページをある `urlId` またはドメインから別のものへ移動します。ダッシュボードの [ドメイン移行ツール](/guide-migrations.html#migrating-domains) と同じ動作です。1リクエストあたり最大100件の移行を送信できます。指定された順序で実行されるため、`a` から `b`、続いて `b` から `c` という移行が正しく機能します。

各移行には `type` があります:

- `urlId` は、`urlId` が `from` と完全に一致するページを移動します。`post-1` は `post-10` には一致しません。
- `domain` は、すべての `urlId` と `url` 内の `from` を検索して置換し、各コメントの `domain` を更新します。どちらの値も `old.example.com` のようなドメインである必要があります。

コメント、ページ、ページのリアクション、投票、通知、サブスクリプションはすべて移動されます。`to` に既にページが存在する場合、2つのページはマージされます。

移行はバッチジョブとして実行されます。レスポンスには `batchJobId` が含まれます。進捗を追うには [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) をポーリングしてください。ジョブが完了すると、移行ごとに結果と `undoId` が含まれ、この `undoId` は90日以内に [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) に渡すことができます。

リクエストは、何かがキューに入る前に検証されます。いずれかの移行が無効な場合、リクエスト全体が `422` で失敗し、何も実行されません。

移行のキューイングは無料です。ジョブの完了時には、移行されたコメント `1000` 件あたり `1` クレジットがかかり、最低 `1` クレジットです。

[inline-code-attrs-start title = 'ページ移行のcURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'ページ移行のリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** 指定された順序で実行されます。最大100件。 **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** 最大1000文字。先頭と末尾の空白は削除されます。 **/
    from: string
    /** "from" と異なる必要があります。最大1000文字。 **/
    to: string
    /** "urlId" は完全に一致するurlIdのみに一致します。"domain" はすべてのurlIdとurl内の値を検索して置換します。 **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'ページ移行のレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** 失敗時に含まれます。invalid-migrationの場合、最初の無効な移行のインデックスを示します。 **/
    reason?: string
    /** 進捗と結果のために GET /api/v1/batch-jobs/:id に渡します。 **/
    batchJobId?: string
}
[inline-code-end]

#### 注意事項

- 同一テナントのジョブは1つずつ、古いものから順に実行されます。2つ目の移行は1つ目の完了を待ちます。
- 新しい `urlId` を指定した `PATCH /api/v1/pages/:id` はページのみを変更し、コメントは変更しません。ページのコメントを移動するには、このルートを使用してください。