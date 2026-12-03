Bir sayfa için beğeni sayısı, isteğe bağlı olarak beğenen kullanıcılarla birlikte.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| urlId | string | Evet |  |
| includeUserInfo | PageReactIncludeUserInfo | Hayır |  |

## Yanıt

Döndürür: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Örnek

[inline-code-attrs-start title = 'getPageLikes Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Sayfa beğenileri alındı:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Kullanıcı: ") << (like.user ? like.user->name : U("Anonim")) << std::endl;
            }
        } else {
            std::wcout << U("Sayfa beğenileri alınamadı") << std::endl;
        }
    })
    .wait();
[inline-code-end]