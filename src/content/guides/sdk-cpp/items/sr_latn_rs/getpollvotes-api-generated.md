Pojedinačni glasovi iza zbirova jedne ankete, od najstarijih ka najnovijim.

Anketa pripada komentaru, pa se glasovi uvek čitaju za jednu anketu istovremeno - commentId je obavezan. To
održava svaki upit na indeksima koje kolekcija već ima.

Poštuje privatnost ankete: glasovi anonimne ankete ne mogu se čitati (poll-anonymous), ni ovde ni po id-u.

## Parametri

| Naziv | Tip | Obavezan | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| options | const GetPollVotesOptions& | Da |  |

## Odgovor

Vraća: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Primer

[inline-code-attrs-start title = 'getPollVotes Primer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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