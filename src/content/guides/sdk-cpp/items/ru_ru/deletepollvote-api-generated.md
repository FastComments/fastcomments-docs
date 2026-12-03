Отменить голос. Вариант, за который он был отдан, возвращает свой счётчик обратно.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| id | string | Да |  |

## Ответ

Возвращает: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/DeletePollVoteResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример deletePollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t pollVoteId = U("vote-987654321");

api->deletePollVote(tenantId, pollVoteId)
    .then([](std::shared_ptr<DeletePollVoteResponse> response) {
        if (response->status == U("success")) {
            std::cout << U("Poll vote deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll vote") << std::endl;
        }
    })
    .wait();
[inline-code-end]