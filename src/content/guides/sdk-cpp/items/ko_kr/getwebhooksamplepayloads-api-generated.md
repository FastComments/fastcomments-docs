웹훅 전송에 사용되는 정확한 형태의 최근 댓글로, 통합 기능 구축(예: Zapier 샘플 데이터)에 활용됩니다. 모든 이벤트는 동일한 댓글 객체를 전달하므로 `event`는 유효하기만 하면 됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| options | const GetWebhookSamplePayloadsOptions& | 예 |  |

## 응답

반환값: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## 예제

[inline-code-attrs-start title = 'getWebhookSamplePayloads 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetWebhookSamplePayloadsOptions options;
options.webhookId = U("wh-8f2b3c9d");

api->getWebhookSamplePayloads(U("my-tenant-123"), options)
    .then([](std::shared_ptr<GetWebhookSamplePayloadsResponse> response) {
        if (response) {
            for (const auto& payload : response->payloads) {
                std::cout << payload.eventName << std::endl;
            }
        }
    })
    .wait();
[inline-code-end]