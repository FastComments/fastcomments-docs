Број лајкова за страницу, опционо са корисницима који су лајковали.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| includeUserInfo | PageReactIncludeUserInfo | Не |  |

## Одговор

Враћа: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Лајкови странице преузети:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Корисник: ") << (like.user ? like.user->name : U("Анонимно")) << std::endl;
            }
        } else {
            std::wcout << U("Преузимање лајкова странице није успело") << std::endl;
        }
    })
    .wait();
[inline-code-end]