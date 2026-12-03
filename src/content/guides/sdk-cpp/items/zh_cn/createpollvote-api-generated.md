对投票进行投票，或将已有投票移动到不同选项。每位投票者在每个投票中最多只有一票，因此对同一投票者再次调用此接口会移动其投票，而不是新增一票。

此接口遵循站点的投票设置：如果投票仅限已登录用户，则仅携带 anonUserId 的投票将被拒绝，且匿名投票会按每个 IP 每个投票进行速率限制。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createPollVoteBody | CreatePollVoteBody | 是 |  |

## 响应

返回：[`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## 示例

[inline-code-attrs-start title = 'createPollVote 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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