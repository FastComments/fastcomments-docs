하나의 배치 작업에 대한 상태, 진행률, 그리고 완료 시 결과입니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |

## 응답

반환값: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetBatchJobAPIResponse.h)

## 예제

[inline-code-attrs-start title = 'getBatchJob 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t batchJobId = U("batch-job-abc-789");

api->getBatchJob(tenantId, batchJobId)
    .then([](std::shared_ptr<GetBatchJobAPIResponse> response) {
        if (response && response->status == U("success")) {
            const auto& job = response->batchJob;
            std::wcout << U("배치 작업 상태: ") << job->status << std::endl;
            std::wcout << U("처리된 항목 수: ") << job->itemsProcessed << std::endl;
        } else {
            std::wcout << U("배치 작업 조회 실패") << std::endl;
        }
    })
    .wait();
[inline-code-end]