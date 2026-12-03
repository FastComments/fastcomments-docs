將 URL 訂閱至評論事件（REST hook 訂閱）。若再次將相同的 URL 訂閱至相同的事件與網域，則會傳回現有的訂閱。傳送內容會以 HMAC 簽署，請參閱 webhooks 指南；舊版的 `token` 標頭永遠不會傳送至 API 訂閱。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createWebhookParams | CreateWebhookParams | 是 |  |

## 回應

傳回：[`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## 範例

[inline-code-attrs-start title = 'createWebhook 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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