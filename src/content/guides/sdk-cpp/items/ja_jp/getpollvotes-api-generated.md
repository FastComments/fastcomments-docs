1つの投票の集計を構成する個々の投票を、古い順に返します。

投票はコメントに紐づいているため、投票は常に1つの投票(ポール)ずつ読み取ります - commentId が必須です。これにより、すべてのクエリがコレクションが既に持つインデックスを利用できます。

投票のプライバシー設定に従います: 匿名投票(poll-anonymous)の投票内容は、ここでも ID によるアクセスでも読み取ることはできません。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| commentId | string | はい |  |
| options | const GetPollVotesOptions& | はい |  |

## レスポンス

戻り値: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## 例

[inline-code-attrs-start title = 'getPollVotes の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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