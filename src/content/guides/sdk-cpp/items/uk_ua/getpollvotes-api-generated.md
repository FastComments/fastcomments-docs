Окремі голоси за підсумками одного опитування, від найстаріших до нових.

Опитування належить до коментаря, тому голоси завжди читаються по одному опитуванню за раз — commentId є обов'язковим. Це
зберігає кожен запит на індексах, які колекція вже має.

Дотримується приватності опитування: голоси анонімного опитування не можна прочитати (poll-anonymous), ні тут, ні за id.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| commentId | string | Так |  |
| options | const GetPollVotesOptions& | Так |  |

## Відповідь

Повертає: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад getPollVotes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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