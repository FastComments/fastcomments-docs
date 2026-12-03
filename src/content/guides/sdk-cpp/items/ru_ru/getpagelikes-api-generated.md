Количество лайков для страницы, опционально с пользователями, которые её лайкнули.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| includeUserInfo | PageReactIncludeUserInfo | Нет |  |

## Ответ

Возвращает: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Лайки страницы получены:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Пользователь: ") << (like.user ? like.user->name : U("Аноним")) << std::endl;
            }
        } else {
            std::wcout << U("Не удалось получить лайки страницы") << std::endl;
        }
    })
    .wait();
[inline-code-end]