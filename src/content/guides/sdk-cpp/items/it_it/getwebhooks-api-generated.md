Elenca i webhook configurati per il tenant, sia le righe gestite dalla dashboard che le sottoscrizioni API.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| options | const GetWebhooksOptions& | Sì |  |

## Risposta

Restituisce: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhooksResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di getWebhooks'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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