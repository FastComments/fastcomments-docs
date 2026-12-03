Користувацькі лічильники реакцій для сторінки, опціонально з користувачами, які відреагували.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| includeUserInfo | PageReactIncludeUserInfo | Ні |  |

## Відповідь

Повертає: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад getPageReacts'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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