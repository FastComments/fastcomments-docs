Najnowsze komentarze w dokładnie takiej postaci, jakiej używają dostarczenia webhooków, przydatne do budowania integracji (na przykład przykładowe dane dla Zapier). Każde zdarzenie dostarcza ten sam obiekt komentarza, więc `event` musi być jedynie poprawny.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| options | const GetWebhookSamplePayloadsOptions& | Tak |  |

## Odpowiedź

Zwraca: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład getWebhookSamplePayloads'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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