單一投票統計背後的個別投票紀錄，由舊到新排列。

投票屬於某則留言，因此投票紀錄一次只能讀取一個投票 - commentId 為必填。這樣可確保每個查詢都使用集合既有的索引。

遵循投票的隱私設定：匿名投票的投票紀錄無法讀取（poll-anonymous），無論是透過此 API 或依 id 讀取皆然。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| options | const GetPollVotesOptions& | 是 |  |

## 回應

回傳：[`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## 範例

[inline-code-attrs-start title = 'getPollVotes 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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