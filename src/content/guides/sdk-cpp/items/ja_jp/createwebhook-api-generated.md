URLをコメントイベントにサブスクライブします(REST hook subscribe)。同じURLを同じイベントとドメインに再度サブスクライブした場合、既存のサブスクリプションが返されます。配信はHMACで署名されます。詳細はwebhooksガイドを参照してください。レガシーな `token` ヘッダーはAPIサブスクリプションには送信されません。

## パラメーター

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| createWebhookParams | CreateWebhookParams | はい |  |

## レスポンス

戻り値: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## 例

[inline-code-attrs-start title = 'createWebhookの例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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