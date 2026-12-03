Отделните гласове зад резултатите на една анкета, най-старите първи.

Анкета принадлежи на коментар, така че гласовете винаги се четат по една анкета наведнъж - commentId е задължителен. Това
поддържа всяка заявка върху индексите, които колекцията вече има.

Спазва поверителността на анкетата: гласовете на анонимна анкета не могат да бъдат прочетени (poll-anonymous), нито тук, нито по id.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| commentId | string | Да |  |
| options | const GetPollVotesOptions& | Да |  |

## Отговор

Връща: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за getPollVotes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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