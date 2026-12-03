Tko je glasao za koju opciju. Anonimne ankete nikada ne odgovaraju, ankete samo za administratore odgovaraju samo za administratora ili moderatora.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| options | const GetPollVotersOptions& | Da |  |

## Odgovor

Vraća: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoterNamesSuccessResponse.h)

## Primjer

[inline-code-attrs-start title = 'Primjer za getPollVoters'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotersOptions options;
options.page = 0;
options.limit = 25;

api->getPollVoters(U("my-tenant-123"), U("comment-9f8a7b6c"), options)
    .then([](std::shared_ptr<GetPollVoterNamesSuccessResponse> response) {
        if (response) {
            auto voters = response->voters;
            for (const auto& voter : voters) {
                std::wcout << U("Voter: ") << voter.name << std::endl;
            }
        } else {
            std::wcerr << U("Failed to retrieve poll voters") << std::endl;
        }
    })
    .wait();
[inline-code-end]