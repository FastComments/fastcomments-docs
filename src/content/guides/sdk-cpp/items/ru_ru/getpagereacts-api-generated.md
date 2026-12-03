Пользовательские счётчики реакций для страницы, опционально с информацией о пользователях, которые отреагировали.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| urlId | string | Да |  |
| includeUserInfo | PageReactIncludeUserInfo | Нет |  |

## Ответ

Возвращает: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример getPageReacts'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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