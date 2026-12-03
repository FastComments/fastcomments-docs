Aangepaste reactie-aantallen voor een pagina, optioneel met de gebruikers die hebben gereageerd.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| includeUserInfo | PageReactIncludeUserInfo | Nee |  |

## Response

Geeft terug: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'getPageReacts Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

boost::optional<PageReactIncludeUserInfo> includeUserInfo = PageReactIncludeUserInfo::TRUE_;

api->getPageReacts(tenantId, urlId, includeUserInfo)
    .then([](std::shared_ptr<GetPageReactsAPIResponse> response) {
        if (response->status == U("success")) {
            auto reacts = response->getPageReactsResult;
            std::wcout << U("Loaded page reacts, count: ") << reacts->reacts.size() << std::endl;
        } else {
            std::wcout << U("Failed to load page reacts") << std::endl;
        }
    })
    .wait();
[inline-code-end]