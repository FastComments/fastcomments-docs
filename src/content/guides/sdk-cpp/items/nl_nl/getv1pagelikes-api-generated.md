## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| options | const GetV1PageLikesOptions& | Ja |  |

## Response

Geeft terug: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV1PageLikes.h)

## Voorbeeld

[inline-code-attrs-start title = 'getV1PageLikes Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://mysite.com/blog/my-article");

GetV1PageLikesOptions options;
options.page = boost::optional<int>(1);
options.itemsPerPage = boost::optional<int>(25);

api->getV1PageLikes(tenantId, urlId, options)
    .then([](pplx::task<std::shared_ptr<GetV1PageLikes>> task) {
        try {
            auto result = task.get();
            utility::cout << U("Page likes retrieved successfully") << std::endl;
        } catch (const std::exception& e) {
            utility::cerr << U("Error: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    });
[inline-code-end]