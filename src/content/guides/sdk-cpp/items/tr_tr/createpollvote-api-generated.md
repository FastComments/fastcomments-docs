Bir ankette oy verin veya mevcut bir oyu farklı bir seçeneğe taşıyın. Bir seçmenin her anket için en fazla bir oyu vardır, bu nedenle aynı seçmen için bu çağrının tekrar yapılması yeni bir oy eklemek yerine mevcut oyunu taşır.

Bu, sitenin anket ayarlarına uyar: oylama yalnızca giriş yapmış kullanıcılarla sınırlıysa, yalnızca anonim bir anonUserId içeren bir oy reddedilir ve anonim oylar IP başına anket başına hız sınırına tabidir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| createPollVoteBody | CreatePollVoteBody | Evet |  |

## Yanıt

Döndürür: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Örnek

[inline-code-attrs-start title = 'createPollVote Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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