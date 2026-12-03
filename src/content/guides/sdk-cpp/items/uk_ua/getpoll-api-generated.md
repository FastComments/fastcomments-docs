## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |

## Відповідь

Повертає: [`GetPollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад getPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = utility::conversions::to_string_t("my-tenant-123");
utility::string_t commentId = utility::conversions::to_string_t("comment-8f3a2b");

api->getPoll(tenantId, commentId)
    .then([](std::shared_ptr<GetPollResponse> response) {
        if (response != nullptr) {
            ucout << U("Опитування успішно отримано.") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Помилка: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]