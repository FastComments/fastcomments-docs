Afgiv en stemme i en afstemning, eller flyt en eksisterende stemme til en anden mulighed. En vælger har højst én stemme pr.
afstemning, så kaldes denne funktion igen for samme vælger, flyttes deres stemme i stedet for at der tilføjes en ny.

Dette følger sitets afstemningsindstillinger: hvis afstemning kun er for loggede brugere, afvises en stemme med kun en
anonUserId, og anonyme stemmer er begrænset pr. IP pr. afstemning.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createPollVoteBody | CreatePollVoteBody | Ja |  |

## Svar

Returnerer: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Eksempel

[inline-code-attrs-start title = 'createPollVote Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
            std::wcout << U("Stemme registreret.") << std::endl;
        }
        else
        {
            std::wcout << U("Afstemning mislykkedes.") << std::endl;
        }
    })
    .wait();
[inline-code-end]