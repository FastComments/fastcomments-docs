Bir anketin toplamlarının arkasındaki bireysel oylar, eskiden yeniye doğru.

Bir anket bir yoruma aittir, bu nedenle oylar her zaman tek seferde bir anket okunarak alınır - commentId zorunludur. Bu, her sorgunun koleksiyonun zaten sahip olduğu indeksler üzerinde kalmasını sağlar.

Anketin gizlilik ayarına uyar: anonim bir anketin oyları okunamaz (poll-anonymous), burada veya id ile.

## Parametreler

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| options | const GetPollVotesOptions& | Yes |  |

## Yanıt

Döndürür: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Örnek

[inline-code-attrs-start title = 'getPollVotes Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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