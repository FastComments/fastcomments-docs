Die einzelnen Stimmen hinter den Ergebnissen einer Umfrage, älteste zuerst.

Eine Umfrage gehört zu einem Kommentar, daher werden Stimmen immer eine Umfrage nach der anderen gelesen - commentId ist erforderlich. Das
hält jede Abfrage auf den Indizes, die die Sammlung bereits hat.

Folgt der Privatsphäre der Umfrage: Die Stimmen einer anonymen Umfrage können nicht gelesen werden (poll-anonymous), weder hier noch per id.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| options | const GetPollVotesOptions& | Ja |  |

## Antwort

Gibt zurück: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Beispiel

[inline-code-attrs-start title = 'getPollVotes Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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