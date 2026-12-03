מנווט כתובת URL לאירוע של תגובה (רישום REST hook). רישום של אותה כתובת URL לאותו אירוע ולאותו דומיין שוב מחזיר את המנוי הקיים. המשלוחים חתומים ב-HMAC, ראו את מדריך ה-webhooks; כותרת ה-`token` המדורגת לעולם אינה נשלחת למנויי API.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| createWebhookParams | CreateWebhookParams | כן |  |

## תשובה

מחזיר: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמת createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreateWebhookParams params;
params.url = utility::string_t(U("https://mysite.com/api/fastcomments-webhook"));
params.event = utility::string_t(U("new-comment"));

api->createWebhook(utility::string_t(U("my-tenant-123")), params)
    .then([](std::shared_ptr<CreateWebhookResponse> response) {
        if (response) {
            utility::cout_t << U("Webhook created: ")
                            << response->id << std::endl;
        }
    })
    .wait();
[inline-code-end]