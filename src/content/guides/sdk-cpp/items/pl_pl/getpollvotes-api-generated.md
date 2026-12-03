Indywidualne głosy stojące za wynikami danej ankiety, od najstarszych.

Ankieta należy do komentarza, więc głosy są zawsze odczytywane dla jednej ankiety naraz - commentId jest wymagane. Dzięki temu każde zapytanie korzysta z indeksów, które kolekcja już posiada.

Respektuje prywatność ankiety: głosów w anonimowej ankiecie nie można odczytać (poll-anonymous), ani tutaj, ani według identyfikatora.

## Parametry

| Nazwa | Typ | Wymagane | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| commentId | string | Tak |  |
| options | const GetPollVotesOptions& | Tak |  |

## Odpowiedź

Zwraca: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład getPollVotes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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