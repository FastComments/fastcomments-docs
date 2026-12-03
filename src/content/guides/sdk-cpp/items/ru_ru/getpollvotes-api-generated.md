Отдельные голоса, стоящие за итогами одного опроса, от старых к новым.

Опрос принадлежит комментарию, поэтому голоса всегда читаются по одному опросу за раз — commentId обязателен. Это позволяет каждому запросу использовать уже существующие индексы коллекции.

Соблюдает настройки приватности опроса: голоса анонимного опроса нельзя прочитать (poll-anonymous), ни здесь, ни по id.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| options | const GetPollVotesOptions& | Да |  |

## Ответ

Возвращает: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример getPollVotes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotesOptions options;
options.limit = 25;

api->getPollVotes(U("my-tenant-123"), U("comment-a1b2c3"), options)
    .then([](std::shared_ptr<GetPollVotesResponse> response) {
        if (response && response->status == U("success")) {
            for (const auto& vote : response->votes) {
                ucout << U("Answer: ") << vote.answer << U(", Count: ") << vote.count << std::endl;
            }
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Failed to get poll votes: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    })
    .wait();
[inline-code-end]