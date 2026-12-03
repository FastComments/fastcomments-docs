## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| id | string | Да |  |

## Отговор

Връща: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoteResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за getPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t voteId = U("poll-vote-8f2b4c");

api->getPollVote(tenantId, voteId)
    .then([](std::shared_ptr<GetPollVoteResponse> response) {
        if (response != nullptr) {
            ucout << U("Гласуването е получено успешно.") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Грешка при получаване на гласуването: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]