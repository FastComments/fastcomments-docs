Števec všečkov za stran, po možnosti skupaj z uporabniki, ki so všečkali.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| urlId | string | Da |  |
| includeUserInfo | PageReactIncludeUserInfo | Ne |  |

## Odgovor

Vrne: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Všečki strani pridobljeni:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Uporabnik: ") << (like.user ? like.user->name : U("Anonimno")) << std::endl;
            }
        } else {
            std::wcout << U("Pridobivanje všečkov strani ni uspelo") << std::endl;
        }
    })
    .wait();
[inline-code-end]