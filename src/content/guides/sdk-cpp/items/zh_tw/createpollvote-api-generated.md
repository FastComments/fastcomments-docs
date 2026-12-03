在投票中記錄一票，或將現有票移至不同選項。每位投票者在每個投票中最多只有一票，因此對同一投票者再次呼叫此方法會移動其票，而非新增一票。

此操作遵循網站的投票設定：若投票設定為僅限已登入使用者，僅帶有 anonUserId 的投票將被拒絕，且匿名投票會依 IP 並按每個投票進行速率限制。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createPollVoteBody | CreatePollVoteBody | 是 |  |

## 回應

回傳：[`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## 範例

[inline-code-attrs-start title = 'createPollVote 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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