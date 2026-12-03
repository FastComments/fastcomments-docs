구독 취소 (REST hook unsubscribe). 이 API를 통해 생성된 구독만 여기서 삭제할 수 있으며, 대시보드에서 관리되는 웹훅은 대시보드에서 수정합니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |

## 응답

반환값: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## 예제

[inline-code-attrs-start title = 'deleteWebhook 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
void deleteWebhookExample()
{
    utility::string_t tenantId = U("my-tenant-123");
    utility::string_t webhookId = U("webhook-abc-789");

    api->deleteWebhook(tenantId, webhookId)
        .then([](std::shared_ptr<APIEmptyResponse> response) {
            if (response) {
                std::cout << "Webhook deleted successfully" << std::endl;
            }
        })
        .then([](pplx::task<std::shared_ptr<APIEmptyResponse>> previousTask) {
            try {
                previousTask.get();
            } catch (const std::exception& e) {
                std::cerr << "Failed to delete webhook: " << e.what() << std::endl;
            }
        })
        .wait();
}
[inline-code-end]