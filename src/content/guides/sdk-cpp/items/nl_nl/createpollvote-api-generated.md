Breng een stem uit op een poll, of verplaats een bestaande stem naar een andere optie. Een stemmer heeft maximaal één stem per
poll, dus als deze functie opnieuw wordt aangeroepen voor dezelfde stemmer, wordt de stem verplaatst in plaats van dat er een extra stem wordt toegevoegd.

Dit volgt de poll-instellingen van de site: als stemmen alleen is toegestaan voor ingelogde gebruikers, wordt een stem met alleen een
anonUserId afgewezen, en anonieme stemmen worden per IP per poll beperkt in snelheid.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createPollVoteBody | CreatePollVoteBody | Ja |  |

## Response

Geeft terug: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'createPollVote Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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