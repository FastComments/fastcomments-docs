ביטולי מינויים (REST hook unsubscribe). ניתן למחוק כאן רק מינויים שנוצרו באמצעות ה-API הזה; webhooks המנוהלים בלוח הבקרה נערכים בלוח הבקרה.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| id | string | כן |  |

## תשובה

מחזיר: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמת deleteWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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