## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| options | const GetV2PageReactsOptions& | Ja |  |

## Antwort

Gibt zurück: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV2PageReacts.h)

## Beispiel

[inline-code-attrs-start title = 'getV2PageReacts Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetV2PageReactsOptions options;
options.sortBy = utility::string_t(U("firstCreatedAtASC"));

api->getV2PageReacts(U("my-tenant-123"), U("https://example.com/blog/post-1"), options)
    .then([](std::shared_ptr<GetV2PageReacts> result) {
        if (result->status == U("success")) {
            ucout << U("Loaded page reacts: ") << result->reacts.size() << std::endl;
        }
    })
    .wait();
[inline-code-end]