ある urlId またはドメインから別の urlId またはドメインへ、コメント、ページ、および関連レコードを移動するバッチジョブをキューに入れます。
"urlId" の移行は完全一致の urlId のみを対象とします。"domain" の移行は、すべての urlId と url 内の値を検索/置換します。
GET /api/v1/batch-jobs/{batchJobId} をポーリングしてください。完了すると、移行ごとの結果と undoId が含まれます。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| migrateAPIPagesData | MigrateAPIPagesData | はい |  |

## レスポンス

戻り値: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## 例

[inline-code-attrs-start title = 'migratePages の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");

auto migrateData = std::make_shared<MigrateAPIPagesData>();
migrateData->setPages({ U("https://example.com/blog/post-1"), U("https://example.com/blog/post-2") });
migrateData->setUrlId(U("url-id-9876"));

api->migratePages(tenantId, migrateData)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Migration job queued") << std::endl;
        } else {
            std::wcerr << U("Failed to queue migration job") << std::endl;
        }
    })
    .wait();
[inline-code-end]