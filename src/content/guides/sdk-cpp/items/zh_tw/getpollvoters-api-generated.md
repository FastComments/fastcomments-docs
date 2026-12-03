誰投票給了哪個選項。匿名投票不會回傳投票者，僅限管理員的投票只會對管理員或版主回傳。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| options | const GetPollVotersOptions& | 是 |  |

## 回應

回傳：[`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoterNamesSuccessResponse.h)

## 範例

[inline-code-attrs-start title = 'getPollVoters 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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