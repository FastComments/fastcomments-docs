列出為租戶設定的 webhooks，包括儀表板管理的資料列與 API 訂閱。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| options | const GetWebhooksOptions& | 是 |  |

## 回應

回傳：[`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhooksResponse.h)

## 範例

[inline-code-attrs-start title = 'getWebhooks 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetWebhooksOptions options;
options.page = 1;
options.limit = 20;

api->getWebhooks(utility::string_t(U("my-tenant-123")), options)
    .then([](std::shared_ptr<GetWebhooksResponse> response) {
        if (response && response->status == utility::string_t(U("success"))) {
            for (const auto& webhook : response->webhooks) {
                std::cout << "Webhook ID: "
                          << conversions::to_utf8string(webhook->id)
                          << " URL: "
                          << conversions::to_utf8string(webhook->url)
                          << std::endl;
            }
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            std::cerr << "Failed to get webhooks: " << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]