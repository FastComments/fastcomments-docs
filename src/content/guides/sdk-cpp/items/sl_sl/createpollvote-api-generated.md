Zabeležite glas na anketi ali premaknite obstoječi glas na drugo možnost. Glasovalec ima največ en glas na anketo, zato ponovni klic za istega glasovalca premakne njegov glas, namesto da bi ga dodal.

To upošteva nastavitve anket na spletnem mestu: če je glasovanje omogočeno samo prijavljenim uporabnikom, je glas z le anonUserId zavrnjen, anonimni glasovi pa so omejeni glede na hitrost na IP naslov na anketo.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createPollVoteBody | CreatePollVoteBody | Da |  |

## Odgovor

Vrne: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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