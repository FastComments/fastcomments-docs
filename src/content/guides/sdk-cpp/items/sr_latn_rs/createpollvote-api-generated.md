Zabeležite glas u anketi ili premestite postojeći glas na drugu opciju. Glasač ima najviše jedan glas po
anketi, tako da ponovno pozivanje za istog glasača premešta njegov glas umesto da dodaje novi.

Ovo poštuje podešavanja ankete sajta: ako je glasanje ograničeno samo na prijavljene korisnike, glas sa samo
anonUserId se odbija, a anonimni glasovi su ograničeni po IP adresi po anketi.

## Parametri

| Ime | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createPollVoteBody | CreatePollVoteBody | Da |  |

## Odgovor

Vraća: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Primer

[inline-code-attrs-start title = 'createPollVote Primer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreatePollVoteBody pollVoteBody;
pollVoteBody.setPollId(U("poll-abc123"));
pollVoteBody.setOptionId(U("option-456"));
pollVoteBody.setVisitorId(U("visitor-7890"));

api->createPollVote(U("my-tenant-123"), pollVoteBody)
    .then([](std::shared_ptr<CreatePollVoteResponse> response)
    {
        if (response->getStatus() == U("success"))
        {
            std::wcout << U("Vote recorded successfully.") << std::endl;
        }
        else
        {
            std::wcout << U("Vote failed.") << std::endl;
        }
    })
    .wait();
[inline-code-end]