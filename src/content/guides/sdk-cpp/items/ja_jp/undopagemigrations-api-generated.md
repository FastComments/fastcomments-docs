1つの migrate-pages ジョブからすべての移行を取り消すバッチジョブをキューに入れます(新しいものから順に処理)。90日間利用可能です。
移行以降に変更されたレコードはそのまま維持されるため、後からの編集が上書きされることはありません。
復元/スキップされた件数を確認するには、GET /api/v1/batch-jobs/{batchJobId} をポーリングしてください。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| undoId | string | はい |  |

## レスポンス

戻り値: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## 例

[inline-code-attrs-start title = 'undoPageMigrations の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t undoId = U("migration-undo-5f4d3c2b1a");

api->undoPageMigrations(tenantId, undoId)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Undo migration job queued") << std::endl;
        } else {
            std::wcout << U("Failed to queue undo job") << std::endl;
        }
    })
    .wait();
[inline-code-end]