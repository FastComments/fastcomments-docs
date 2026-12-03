一个批处理任务的状态、进度，以及完成后的结果。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 响应

返回：[`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## 示例

[inline-code-attrs-start title = 'getBatchJob 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("批处理任务状态: ") << job->status << std::endl;
            std::wcout << U("已处理条目数: ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("获取批处理任务失败") << std::endl;
        }
    })
    .wait();
[inline-code-end]