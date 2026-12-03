將批次工作排入佇列，以最新到最舊的順序反轉某個 migrate-pages 工作的每一次遷移。可用期限為 90 天。
遷移後有變更的記錄將保持不變，因此之後的編輯永遠不會被覆寫。
請輪詢 GET /api/v1/batch-jobs/{batchJobId} 以取得已還原/已略過的數量。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| undoId | string | 是 |  |

## 回應

回傳：[`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## 範例

[inline-code-attrs-start title = 'undoPageMigrations 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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