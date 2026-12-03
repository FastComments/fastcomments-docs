Wyświetla listę webhooków skonfigurowanych dla tenanta, zarówno wierszy zarządzanych z pulpitu, jak i subskrypcji API.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| options | const GetWebhooksOptions& | Tak |  |

## Odpowiedź

Zwraca: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhooksResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład getWebhooks'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
            std::cerr << "Nie udało się pobrać webhooków: " << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]