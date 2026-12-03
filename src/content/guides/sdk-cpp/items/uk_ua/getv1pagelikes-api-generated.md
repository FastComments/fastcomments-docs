## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| urlId | string | Так |  |
| options | const GetV1PageLikesOptions& | Так |  |

## Відповідь

Повертає: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV1PageLikes.h)

## Приклад

[inline-code-attrs-start title = 'Приклад getV1PageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
            utility::cout << U("Лайки сторінки успішно отримано") << std::endl;
        } catch (const std::exception& e) {
            utility::cerr << U("Помилка: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    });
[inline-code-end]