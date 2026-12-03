Εμφανίζει τα webhooks που έχουν ρυθμιστεί για τον tenant, τόσο τις εγγραφές που διαχειρίζεται το dashboard όσο και τις συνδρομές μέσω API.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| options | const GetWebhooksOptions& | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhooksResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getWebhooks'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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