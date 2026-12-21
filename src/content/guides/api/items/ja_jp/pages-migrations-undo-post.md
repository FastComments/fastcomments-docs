[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このルートは、1回の [`POST /api/v1/pages/migrations`](#pages-migrations-post) ジョブによるすべての移行を取り消します。`undoId` は、完了した移行ジョブを [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) で取得してください。`undoId` は90日間、かつ1回のみ使用できます。

取り消しは移行と同様にバッチジョブとして実行され、レスポンスにはその `batchJobId` が含まれます。ジョブが完了すると、`pageMigrationUndoResult` に以下が報告されます:

- `restored`: 移行前の値に戻されたレコード。
- `skipped`: 移行後に変更された、または既に存在しないためそのまま残されたレコード。後から行われた編集が上書きされることはありません。
- `notRestorable`: 2つのページの統合や重複ページリアクションの削除の際に移行によって削除されたレコード。これらは復元できません。

移行は新しいものから順に取り消されるため、`a` から `b`、その後 `b` から `c` という連鎖は `a` まで遡って解除されます。途中で失敗した移行ジョブでも取り消しは可能で、失敗前に行われた変更が元に戻されます。

取り消しのキューイング自体は無料です。ジョブの完了時には、復元されたレコード `1000` 件につき `1` クレジット、最低 `1` クレジットが課金されます。

[inline-code-attrs-start title = 'ページ移行取り消し cURL 例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'ページ移行取り消し リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'ページ移行取り消し レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * 失敗時に含まれます。
     * undo-not-found (404): この undoId を持つ移行が存在しないか、90日より古い場合。
     * already-undone (409) と undo-in-progress (409): 移行が既に取り消されたか、その取り消しがキューに入っているか実行中の場合。
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** 失敗時に含まれます。 **/
    reason?: string
    /** 進捗と結果の確認には GET /api/v1/batch-jobs/:id に渡してください。 **/
    batchJobId?: string
}
[inline-code-end]