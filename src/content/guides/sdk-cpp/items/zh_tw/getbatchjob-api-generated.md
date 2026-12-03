單一批次工作的狀態、進度，以及完成後的結果。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

回傳：[`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## 範例

[inline-code-attrs-start title = 'getBatchJob 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("批次工作狀態：") << job->status << std::endl;
            std::wcout << U("已處理項目數：") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("無法取得批次工作") << std::endl;
        }
    })
    .wait();
[inline-code-end]