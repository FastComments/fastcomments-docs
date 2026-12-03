תגובות אחרונות בדיוק בצורה שבה משתמשות משלוחי webhook, לצורך בניית אינטגרציות (למשל נתוני דוגמה של
Zapier). כל אירוע משלח את אותו אובייקט תגובה, ולכן `event` רק צריך להיות תקף.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| options | const GetWebhookSamplePayloadsOptions& | כן |  |

## תשובה

מחזיר: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getWebhookSamplePayloads'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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