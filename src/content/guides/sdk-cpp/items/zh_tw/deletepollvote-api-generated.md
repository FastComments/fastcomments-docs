撤回投票。被投票的選項將收回其票數。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |

## 回應

返回：[`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/DeletePollVoteResponse.h)

## 範例

[inline-code-attrs-start title = 'deletePollVote 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t pollVoteId = U("vote-987654321");

api->deletePollVote(tenantId, pollVoteId)
    .then([](std::shared_ptr<DeletePollVoteResponse> response) {
        if (response->status == U("success")) {
            std::cout << U("Poll vote deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll vote") << std::endl;
        }
    })
    .wait();
[inline-code-end]