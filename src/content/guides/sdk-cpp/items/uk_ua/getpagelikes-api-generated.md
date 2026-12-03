Кількість лайків для сторінки, опціонально з користувачами, які її лайкнули.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| includeUserInfo | PageReactIncludeUserInfo | Ні |  |

## Відповідь

Повертає: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Лайки сторінки отримано:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Користувач: ") << (like.user ? like.user->name : U("Анонімний")) << std::endl;
            }
        } else {
            std::wcout << U("Не вдалося отримати лайки сторінки") << std::endl;
        }
    })
    .wait();
[inline-code-end]