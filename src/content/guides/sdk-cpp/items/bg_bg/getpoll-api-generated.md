## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |

## Отговор

Връща: [`GetPollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за getPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = utility::conversions::to_string_t("my-tenant-123");
utility::string_t commentId = utility::conversions::to_string_t("comment-8f3a2b");

api->getPoll(tenantId, commentId)
    .then([](std::shared_ptr<GetPollResponse> response) {
        if (response != nullptr) {
            ucout << U("Анкетата е получена успешно.") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Грешка: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]